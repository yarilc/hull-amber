# Design

## Context

`claude-container` tracks `sandbox-container` shared components (`launcher/`, `network/`, `setup/`, and `SHARED_TESTS`) through `tests/test_reference_copy.py` and `tools/propagate.py`. Currently `claude-container` is clean on `main` at `sandbox-ref-37` (`be37568`). See `proposal.md` for motivation and scope.

All 17 shared changes between `sandbox-ref-37` and `sandbox-ref-38` (`8f5495a`) are confined to `network/mirror*.py`, `setup/common.py`, `setup/mirrors.py`, `setup/toolchains.py`, `setup/mirror-catalog/*.json`, `setup/toolchain-catalog/*.json`, and three shared test modules (`tests/test_dependency_mirror.py`, `tests/test_mirror_profiles.py`, `tests/test_toolchains.py`). A dry run of `tools/propagate.py ../claude-container sandbox-ref-37 sandbox-ref-38` reports zero `review:` lines and zero `not adopted` files: `tests/test_network_runtime.py` already copies `setup/mirror-catalog/` recursively via `shutil.copytree`, and `Containerfile`, `.containerignore`, `network/Containerfile`, `network/.containerignore`, `claude-container.ps1`, and `.gitattributes` are unchanged.

## Goals / Non-Goals

**Goals:**
- Adopt all 17 shared files byte-for-byte from `sandbox-ref-38` (`8f5495a6a12b4698e106ebdf0103dafed30811a4`) using `tools/propagate.py --apply`.
- Keep Claude's `provider` default, authentication methods (`anthropic-account`, `anthropic-api`), `CLAUDE_YOLO`, `CLAUDE_CONTAINER_*` variable prefix, and runtime tests intact.
- Align `docs/setup.md`, `docs/network-contract.md`, `docs/validation.md`, and Claude's OpenSpec specs (`dependency-mirror`, `toolchain-library`) with `sandbox-ref-38`.
- Verify every host-runnable unit suite across Python `3.11.2`, `localhost/docgen:1.0.0` (Python `3.12.3`), and Rocky Linux 9 (`c7307cfbcff9`, Python `3.9.25`) in the working session.

**Non-Goals:**
- Modifying any shared file locally in `claude-container` (any shared defect stops adoption for a fix in `sandbox-container`).
- Copying reference-only scripts/specs (`tools/mirror-validate.{sh,ps1}`, `tests/test_mirror_validate.py`, `mirror-validation` spec) into `claude-container`.
- Propagating `sandbox-ref-38` to the other four sibling wrappers (`codex-container`, `antigravity-container`, `opencode-container`, `pi-container`) in this change.

## Decisions

1. **Clean-tree stash around `tools/propagate.py --apply`.**
   - `tools/propagate.py --apply` refuses a dirty working tree and creates branch `adopt-sandbox-ref-38` itself.
   - Decision: keep `main` clean during planning (leaving only the untracked `openspec/changes/adopt-sandbox-ref-38/` directory), then at the start of apply run `git stash push -u -- openspec/changes/adopt-sandbox-ref-38`, invoke `python3 -I tools/propagate.py ../claude-container sandbox-ref-37 sandbox-ref-38 --apply` from `sandbox-container`, and `git stash pop` onto the newly created `adopt-sandbox-ref-38` branch.
   - Alternative rejected: copying files manually onto a hand-created branch — bypasses `propagate.py`'s fork/manifest/document guards.

2. **No per-agent code or build-context edits.**
   - `network/mirror.py` and `network/mirror_policy.py` are already admitted by `network/.containerignore` and copied by `network/Containerfile`; `setup/common.py` `MANIFEST` carries the four new `setup/mirror-catalog/*.json` files automatically; `tests/test_network_runtime.py` copies `setup/mirror-catalog/` via `shutil.copytree`.
   - Decision: leave `Containerfile`, `.containerignore`, `agent/`, `launcher/`, and Claude's per-agent tests untouched, and verify `tests.test_image_pins` and `tests.test_alignment` after `--apply`.

3. **Documentation alignment scoped to Claude's `docs/setup.md`, `docs/network-contract.md`, and `docs/validation.md`.**
   - `propagate.py --apply` updates `README.md` (1 tag mention) and moves the `Contract adoption` cells of `Sandbox (reference)` and `Claude` in `docs/network-contract.md`.
   - Decision: manually port the `Dependency mirror profiles` prose updates from `sandbox-container/docs/setup.md` using `claude-container` command names (omitting reference-only `tests/mirror_rpm_runtime.py` and Molecule fixture paragraphs), copy the full `Sandbox (reference)` parity row from `sandbox-container/docs/network-contract.md`, update Claude's `Real enforcement` cell (recording both the completed `sandbox-ref-37` Windows 11 PowerShell 7 validation and the `sandbox-ref-38` working-session adoption checks), and append `## Adoption of sandbox-ref-38` to `docs/validation.md`.

## Risks / Trade-offs

- **Shared mirror library forward-compatibility:** Until `claude-container` adopts `sandbox-ref-38` and operators refresh `--container-setup`, any `go-public` profile using the new `sumdb` field in `~/.local/share/sandbox-mirrors` is rejected by `sandbox-ref-37` `mirror_policy.py`. -> **Mitigation:** Adopt `sandbox-ref-38` and document the required `--container-setup` / `--container-install` refresh with image rebuild.
- **Real-engine suites unavailable offline in the working session:** `localhost/claude-code:latest`, `localhost/claude-guard-toolchain:development`, and lint images are absent in this guarded session. -> **Mitigation:** Run full non-runtime unit discovery across Python 3.11.2, 3.12.3 (`docgen:1.0.0`), and 3.9.25 (Rocky 9 `c7307cfbcff9`), cite `sandbox-ref-38` reference live Windows Go validation, and schedule `tools/adoption-run.sh` and `tools/mirror-validate.{sh,ps1}` (including live `go get` and `provider` + `/mirror/` coexistence) as explicit post-closure follow-up.
- **Stale installed toolchain metadata:** Already-installed language toolchains in `~/.local/share/sandbox-toolchains` keep their old `notes`/`registries` until re-added. -> **Mitigation:** Document `claude-container --container-toolchain add <name>` in `docs/setup.md`.

## Migration Plan

1. Apply `sandbox-ref-37` -> `sandbox-ref-38` via `tools/propagate.py --apply`, update Claude docs/parity/validation, and complete in-session verification.
2. Sync `dependency-mirror` and `toolchain-library` specs, archive `adopt-sandbox-ref-38`, commit on `adopt-sandbox-ref-38`, merge `--no-ff` onto `main`, and copy Claude's updated parity row back to `sandbox-container` and the other sibling wrappers.
3. On each operator host (Windows Podman Machine, WSL, Rocky Linux 9): pull `main` and rerun `.\claude-container.ps1 --container-install` (Windows) or `claude-container --container-setup` (Linux/WSL) with image refresh enabled so the egress proxy image (`network/mirror*.py`) and installed release catalogs update. Rollback uses the retained previous release under `~/.local/lib/claude-container/releases/` with its matching proxy image (and removing any `sumdb`-bearing Go profile if rolling back to `sandbox-ref-37`).
