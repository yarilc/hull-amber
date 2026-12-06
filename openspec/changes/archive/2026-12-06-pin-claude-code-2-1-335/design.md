# Design

## Context

See `proposal.md` (Why) for motivation and the 72-hour soak selection. (This change supersedes the initial `pin-claude-code-2-1-334` draft after live `npm view` timestamps confirmed `2.1.335` was published at `2026-12-02T21:54:01.311Z`, more than 72 hours before `2026-12-06T03:27Z`.)

`docs/validation.md` ("Updating pinned image inputs") governs runtime image updates in `hull-amber`: changing `CLAUDE_CODE_VERSION` requires revalidating the provider endpoint inventory and updating `tested.cli` in `agent/policies/default.json` in the same change. `tests/test_image_pins.py` enforces exact pins and rejects divergence between `Containerfile` and `tested.cli`.

The current policy (`anthropic-2026-11-08-v2`) allows `api.anthropic.com:443` (`anthropic-api`) plus `platform.claude.com:443` (`anthropic-account`), previously revalidated on `2.1.325` (2026-11-18) by scanning the installed binary/bundle for Anthropic `https://` URLs and running a credential-free check through the proxy.

## Goals / Non-Goals

**Goals:**
- Verify exact UTC npm publish timestamps for `@anthropic-ai/claude-code` and `@fission-ai/openspec` against the 72-hour cutoff.
- Pin Claude Code `2.1.335` and OpenSpec `2.3.0` while keeping the `node:22-bookworm-slim` base digest unchanged.
- Re-run the credential-free endpoint inventory on `2.1.335` and diff it host by host against the `2.1.325` record.
- Confirm that every optional-traffic control in `AGENT_PROVIDER_ENV` (`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`, `DISABLE_AUTOUPDATER`, `DISABLE_TELEMETRY`, `DISABLE_ERROR_REPORTING`, `ENABLE_CLAUDEAI_MCP_SERVERS`, `CLAUDE_CODE_DISABLE_ARTIFACT`) and `--dangerously-skip-permissions` remain present in `2.1.335`.
- Confirm offline OpenSpec `2.3.0` behavior inside the rebuilt image using `--scope project` so skills stay out of the ephemeral `/hull-home` tmpfs.

**Non-Goals:**
- Updating `node:22-bookworm-slim` (including `22.23.5` or aligning the multi-platform index digest from `hull-core`).
- Modifying `agent/launcher.sh`, `agent/readme-notes.md`, or any shared file tracked by `tests/test_reference_copy.py`.
- Migrating Claude Code from `@anthropic-ai/claude-code` on npm to standalone native binaries.
- Running real-account or real-API-key checks (deferred to the operator).
- Adopting new Claude Code `2.1.326`–`2.1.335` features (such as `claude mcp add --web`, `easel`, `REVIEW.md` workflows, or Enterprise Admin Console sign-in changes).

## Decisions

- **Authoritative npm timestamp gate.**
  - *Choice:* Check `npm view ... time --json` against the 72-hour cutoff.
  - *Rationale:* Web-search summaries rounded `2.1.335` to `2026-12-03` in local timezones, whereas npm's UTC timestamp (`2026-12-02T21:54:01.311Z`) confirmed `2.1.335` is eligible while `2.1.336` (`2026-12-03T18:09:26.098Z`) is not.
  - *Alternative rejected:* Staying on `2.1.334` or using `stable` (`2.1.332`).
- **Keep the existing npm installation path for this bump.**
  - *Choice:* Update `ARG CLAUDE_CODE_VERSION` in place on npm despite upstream deprecation notice.
  - *Rationale:* Keeps this change a pure pin bump with minimal blast radius; switching to pinned per-architecture native artifacts plus SHA verification changes build transport and `tests/test_image_pins.py` contracts and belongs in its own change.
  - *Alternative rejected:* Combining native-installer migration with a routine version bump.
- **Reuse the 2026-11-08 / 2026-11-18 credential-free inventory method.**
  - *Choice:* Static `https://` URL scan of the installed CLI plus a dummy-key `claude -p` run in provider mode under the logging proxy.
  - *Rationale:* Directly comparable to the previous table, repeatable without credentials.
  - *Alternative rejected:* Skipping the inventory and updating `tested.cli` from `--version` alone (contradicts `runtime-image` maintenance requirements).
- **Spec delta only on required-host changes.**
  - *Choice:* Retain `skip_specs: true` and revision `anthropic-2026-11-08-v2` while allowed required hosts stay `api.anthropic.com` and `platform.claude.com`.
  - *Rationale:* Optional hosts (telemetry, plugin/Git fetches, `claude.ai` web connectors, browser-only OAuth pages) stay denied by the proxy and do not alter policy behavior. If `2.1.335` requires a new host, pause implementation and add a `network-egress` delta with a new policy revision (`anthropic-2026-12-06-v1`).
- **Native-control presence check.**
  - *Choice:* Verify `claude --help` lists `--dangerously-skip-permissions` and scan the installed CLI for every variable name in `AGENT_PROVIDER_ENV`.
  - *Rationale:* A renamed or removed toggle is a lost behavior and stops the change for an explicit user decision.
- **OpenSpec `2.3.0` tested with project scope only.**
  - *Choice:* Exercise the offline OpenSpec round trip with project-local scope rather than global `~/.agents/skills/`.
  - *Rationale:* In shared-state mode `/hull-home` is an ephemeral 512 MiB tmpfs (`agent/profile.json` persists only `.claude` and `.config/openspec`). Persisting `.agents/skills` from the host would widen mount boundaries and is out of scope for a pin bump.

## Risks / Trade-offs

- [`2.1.335` hits a new host during startup or `-p`] -> Detected by the static URL scan and dummy-key logging-proxy run; the guard fails closed (`policy-denied`), and any genuinely required host triggers a stop and a `network-egress` delta.
- [`2.1.333`–`2.1.335` strict `--allowedTools` / `--tools` parsing affects user wrapper scripts] -> `hull-amber` does not invoke those flags itself; document the single comma-separated string workaround in `docs/validation.md` so callers have immediate guidance (fixed upstream in `2.1.337`).
- [An optional-traffic variable in `AGENT_PROVIDER_ENV` was dropped or renamed between `2.1.325` and `2.1.335`] -> Caught by the CLI string scan before completing the change; escalates to the user as a lost behavior.
- [Users run `openspec init` without `--scope project` in shared-state mode and lose skills after exit] -> Recorded in `docs/validation.md` and proposal/design notes; updating `agent/readme-notes.md` (and re-rendering `README.md`) is kept outside this pure pin bump.

## Migration Plan

1. Confirm npm timestamps and run the baseline pin/unit tests.
2. Apply the pin, policy metadata, and test updates; rebuild `localhost/hull-amber` with `HULL_AMBER_NETWORK=unrestricted HULL_AMBER_MAINTENANCE=1 ./hull-amber.sh --hull-build`.
3. Run the inventory, native-control checks, dummy-key run, offline OpenSpec round trip, and credential-free/runtime test suites; record findings in `docs/validation.md` and `docs/network-contract.md`.
4. Commit and push `main`, then rerun `--hull-setup` (or `--hull-qualify`) on each host to rebuild and requalify protected installations.
5. **Rollback:** tag any prior local image before rebuilding (`localhost/hull-amber:previous`) or revert `Containerfile`, `agent/policies/default.json`, and test literals, then rebuild and rerun `--hull-setup`.
