# Proposal

## Why

The `hull-amber` runtime image pins Claude Code `2.1.325` (2026-11-13) and OpenSpec `2.0.0` (2026-11-11). Applying the agreed 72-hour soak rule on 2026-12-06 against the authoritative npm `time` registry timestamps selects Claude Code **`2.1.335`** (`2026-12-02T21:54:01.311Z`) and OpenSpec **`2.3.0`** (`2026-12-02T23:50:10.174Z`) as the newest stable releases at least 72 hours old. Later Claude Code releases (`2.1.336` at `2026-12-03T18:09:26.098Z` and `2.1.337` at `2026-12-04T17:10:04.750Z`) are below the 72-hour cutoff. (The npm `stable` dist-tag is `2.1.332` from `2026-11-24T22:06:38.097Z`, superseded by the 72-hour rule as in the 2026-11-18 bump.)

## What Changes

- **`Containerfile`**:
  - Move `CLAUDE_CODE_VERSION` from `2.1.325` to `2.1.335`.
  - Move `OPENSPEC_VERSION` from `2.0.0` to `2.3.0`.
  - Keep the `node:22-bookworm-slim` base image digest unchanged (`sha256:4b150b48...`, Node `22.23.4`, which satisfies OpenSpec's `>= 22.20.0` requirement).
- **`agent/policies/default.json`**:
  - Update `tested.cli` to `2.1.335` with the new inventory date.
  - Keep policy revision `anthropic-2026-11-08-v2` unless the static endpoint inventory identifies a new required host.
- **Tests:**
  - `tests/test_image_pins.py`: update the diverging-CLI mutation (`2.1.335` -> `2.1.336`) and the OpenSpec version-range mutation (`2.3.0` -> `^2.3.0`).
  - `tests/test_network_runtime.py`: update the expected version string to `2.1.335`.
- **Documentation:**
  - `docs/network-contract.md`: update the measurement note to name `2.1.335`.
  - `docs/validation.md`: add a dated maintenance entry recording the npm UTC timestamp verification, endpoint inventory diff, native-control checks, and suite results.
- **Revalidation:** repeat the credential-free endpoint inventory of `2.1.335` for `anthropic-api` and `anthropic-account`, verify native flags and `AGENT_PROVIDER_ENV` variables, and run the credential-free and real-engine suites.
- **Notable upstream behavior notes (no wrapper change in this pure pin bump):**
  - OpenSpec `2.1.0`+ changes the default of `openspec init` to global scope (`~/.agents/skills/`). In `hull-amber` shared-state mode, `/hull-home` is an ephemeral tmpfs (only `.claude` and `.config/openspec` persist), so operators running `openspec init` inside a container must pass `--scope project` and decline migrating local skills to global scope during `openspec update`. OpenSpec `2.1.1`+ bundles skills inside the npm package, enabling offline skill installation inside restricted sessions. OpenSpec `2.2.0` adds the `/openspec` skill router while keeping explicit `/openspec-*` skills compatible; `2.3.0` adds opt-in Lifecycle Actions.
  - Claude Code `2.1.333`–`2.1.335` enforces stricter parsing of `--allowedTools` and `--tools` (multi-value space-separated lists or bare legacy names can fail at startup; callers must pass a single comma-separated string). `hull-amber` does not pass these flags itself, but user scripts or aliases may.
  - Claude Code `2.1.335` adds `claude mcp add --web` (registers remote MCP servers as `claude.ai` connectors), `/claude-api harness-audit`, and expanded slash-command tab completion; `ENABLE_CLAUDEAI_MCP_SERVERS=false` remains set in `AGENT_PROVIDER_ENV`.
  - Anthropic has marked global npm installation of `@anthropic-ai/claude-code` deprecated upstream; staying on npm keeps this change a pure pin bump, while any future move to standalone native binaries with recorded checksums is deferred to a separate change.

No shared launcher file, agent launcher hook, or base image digest changes, and no new `hull-ref-*` tag is created.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None expected. Existing `runtime-image` requirements already mandate exact recorded pins matching `tested.cli`, and `network-egress` profiles remain unchanged unless the `2.1.335` inventory finds a new required host. If a new required host appears, implementation stops so a `network-egress` delta can be added before continuing. Until then `skip_specs: true` applies.

## Impact

- **Files:** `Containerfile`, `agent/policies/default.json`, `tests/test_image_pins.py`, `tests/test_network_runtime.py`, `docs/network-contract.md`, `docs/validation.md`.
- **Image identity:** changes `localhost/hull-amber`; operators must rebuild with exact `HULL_AMBER_MAINTENANCE=1` and rerun `--hull-setup` (or `--hull-qualify`) on each host.
- **Out of scope:** updating `node:22-bookworm-slim` (e.g., to `22.23.5`), modifying `agent/launcher.sh` or `agent/readme-notes.md`, bumping sibling repositories (`hull-core`, `hull-quartz`, `hull-slate`), refreshing workspace-root `.agents/skills`, and migrating away from npm installation.
- **Deferred checks:** real-account and real-API-key authenticated verification stays with the operator after implementation.
