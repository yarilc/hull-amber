# Tasks

## 1. Registry gate and baseline

- [x] 1.1 Query `npm view @anthropic-ai/claude-code time --json` and `npm view @fission-ai/openspec time --json` directly against npm. Confirm `2.1.335` (`2026-12-02T21:54:01.311Z`) and `2.3.0` (`2026-12-02T23:50:10.174Z`) are exact published non-prerelease versions at least 72 hours old and that `2.1.336` is still below the cutoff.
- [x] 1.2 Check `localhost/hull-amber:latest` in the active Podman engine (if present, record its ID and versions and tag it `localhost/hull-amber:previous`; if absent in a fresh session engine, record that absence), and run `python3 -m unittest tests.test_image_pins` plus the credential-free unit suite on the unchanged tree to capture the baseline output.

## 2. Pins, policy, and pin tests

- [x] 2.1 Set `ARG CLAUDE_CODE_VERSION=2.1.335` and `ARG OPENSPEC_VERSION=2.3.0` in `Containerfile` (leaving the `node:22-bookworm-slim` base digest unchanged), update `tested.cli` in `agent/policies/default.json` to `2.1.335` with the inventory date (keeping revision `anthropic-2026-11-08-v2` pending task 3.3), and update version literals in `tests/test_image_pins.py` (diverging-CLI mutation `2.1.335` -> `2.1.336`, OpenSpec range `2.3.0` -> `^2.3.0`) and `tests/test_network_runtime.py` (`2.1.335`). Verify by running `python3 -m unittest tests.test_image_pins` and confirming all tests pass with mutations rejected.
- [x] 2.2 Run `git grep -nE '2\.1\.325|OPENSPEC_VERSION' -- ':!docs/validation.md' ':!openspec/changes/archive'` and verify no active pin or runtime assertion still expects `2.1.325` or `2.0.0` (historical prose excluded).

## 3. Build, endpoint inventory, and native controls

- [x] 3.1 Rebuild `localhost/hull-amber:latest` with maintenance authorization and its `build-inputs-hash` label (using `./hull-amber.sh --hull-build` against the rootless Unix socket). Verify `claude --version` reports `2.1.335` and `openspec --version` reports `2.3.0` inside the rebuilt image, and record the new image ID.
- [x] 3.2 Verify native controls in the rebuilt image: confirm `claude --help` lists `--dangerously-skip-permissions`, and scan the installed CLI for every variable name in `AGENT_PROVIDER_ENV` (`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`, `DISABLE_AUTOUPDATER`, `DISABLE_TELEMETRY`, `DISABLE_ERROR_REPORTING`, `ENABLE_CLAUDEAI_MCP_SERVERS`, `CLAUDE_CODE_DISABLE_ARTIFACT`). Stop and report to the user if any flag or variable is missing.
- [x] 3.3 Repeat the static `https://` URL endpoint inventory of `2.1.335` using the 2026-11-08 / 2026-11-18 method and diff the host table against `2.1.325`. Verify no new required host appeared for `anthropic-api` or `anthropic-account`; if one did, stop and agree with the user on a `network-egress` delta and new policy revision (`anthropic-2026-12-06-v1`).
- [x] 3.4 Run `claude -p` in `provider` mode with a dummy API key under the logging proxy and verify in the diagnostics/logs that every attempted destination outside the profile is denied by the guard (`policy-denied`). Record all observed hosts.
- [x] 3.5 Update the measured-version note in `docs/network-contract.md` to reference CLI `2.1.335` and the new inventory date, and verify the table matches `agent/policies/default.json`.

## 4. Integration suites, OpenSpec check, and validation record

- [x] 4.1 Run the offline OpenSpec `2.3.0` round trip in `--hull-shell` (with `--network=none` / offline guard) using project-local scope (temporary directory: `openspec init --scope project --tools none`, `new change`, `validate --all`, `list --json`) and verify it exits 0 without writing skills to `/hull-home/.agents/skills/` and without network access.
- [x] 4.2 Run the credential-free unit suites and `bash tests/run-runtime.sh` across all applicable modes (`--setup`, `--setup-runtime`, `--qualification`, `--wrapper`, `--guard`, `--network-policy`, `--network`, and default). Verify every test passes (or matches documented baseline environment skips under the old-test gate).
- [x] 4.3 Run `bash ../hull-core/tools/shellcheck.sh .` (if pinned image is available; otherwise `bash -n`), `python3 -I ../hull-core/tools/legacy-names.py .`, and `git diff --check`. Verify zero new findings.
- [x] 4.4 Add a dated entry to `docs/validation.md` documenting the 72-hour rule and npm UTC timestamps, old/new image IDs, unchanged base digest, inventory diff, native-control scan, dummy-key run, suite results, the OpenSpec `2.1+` `--scope project` caveat in shared-state mode, and the Claude Code `2.1.333`–`2.1.335` comma-separated `--allowedTools`/`--tools` note. Verify completeness by reviewing against `docs/validation.md` ("Updating pinned image inputs").
- [x] 4.5 Run `openspec validate pin-claude-code-2-1-335 --strict` and verify exit 0 with zero errors before committing on `main`.

## Workflow follow-up

- Push `main` and rerun `--hull-setup` (or `--hull-qualify` for manual protected installations) on each host because the runtime image identity changed.
- Run deferred authenticated operator checks (real Claude account sign-in/request/refresh and, when available, real `ANTHROPIC_API_KEY`).
- Archive the change with `/openspec-archive-change` for `pin-claude-code-2-1-335` (sync specs only if a `network-egress` delta was added).
- Track future migration away from deprecated npm installation of `@anthropic-ai/claude-code` in a separate change.
