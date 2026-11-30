# Design

## Context

See [proposal.md](proposal.md) for motivation and scope. `claude-container` currently adopts `sandbox-ref-36` (`ce2c9d2`). Reference tag `sandbox-ref-37` (`be37568`) bundles three functional reference changes (`add-read-only-dependency-mirror`, `fix-mirror-build-context-and-windows-profiles`, and `fix-mirror-python39-verify-and-wrapper-test`) plus reference-only tooling changes (`speed-up-wrapper-adoptions`, `close-changes-in-working-session`, `add-mirror-delta-validation-scripts`).

The reference validated `sandbox-ref-37` (`be37568`) across all three target host platforms:
- **Native Rocky Linux 9 (`Python 3.9.25`, Podman `5.8.0`):** `tools/shellcheck.sh .`, `tools/powershell.sh .`, and `tools/mirror-validate.sh .` (`22 passed, 0 failed, 0 skipped`, including 5-ecosystem `--container-mirror verify` on Python 3.9 and nested Rocky 9 / AL2023 DNF `gpgcheck=1`).
- **WSL:** `tools/mirror-validate.sh .` (`21 passed, 0 failed, 1 skipped`).
- **Windows Podman Machine (PowerShell 7):** `tools/mirror-validate.ps1` (`23 passed, 0 failed, 1 skipped`).

Inspecting the `tools/propagate.py` dry run (`sandbox-ref-36` → `sandbox-ref-37`) and all Claude-owned `review:` lines revealed five concrete per-agent integration points that require updates beside the copied shared files:
1. `Containerfile:65` and `.containerignore:7-8` omit `network/revisions.py`, which `network/mux.py` and `network/relay.py` now import inside the runtime image.
2. `tests/test_runtime.py:420-427` (`test_build_context_excludes_sensitive_and_unrelated_files`) checks an explicit allowlist of runtime build-context files and must include `network/revisions.py`.
3. `tests/test_network_runtime.py` omits `setup/mirrors.py` / `setup/mirror-catalog/` in `setUp()` (`:90-94`) and mutates `mux=1` → `mux=2` in `test_readiness_binds_policy_guard_and_protocol` (`:806`), which becomes a no-op under `MUX_PROTOCOL = 2`.
4. `tests/test_setup_runtime.py` asserts `enforced revision=abi3-seccomp-mux-v1` (`:139`) instead of `abi3-seccomp-mux-v2`, and mutates `network/proxy.py` via `.replace("' mux=1 tls=' + ENFORCEMENT", "' mux=1'")` (`:148`), which no longer matches `network/proxy.py`'s f-string `f"{policy_identity} guard={manifest['sha256']} mux={MUX_PROTOCOL} tls={ENFORCEMENT}\n"`.
5. `tests/test_setup_wrapper.py` asserts `'must be offline, provider, or unrestricted'` (`:283`) instead of `'must be offline, mirror, provider, or unrestricted'`, and does not exercise saved `mirror` mode or `mirror` setup answers.

## Goals / Non-Goals

**Goals:**
- Copy all 43 changed/added shared files from `sandbox-ref-37` (`be37568`) byte-identically using `tools/propagate.py`, with `tests/test_reference_copy.py` pinning the tag and SHA-256 digests.
- Keep `claude-container`'s agent-specific contract intact: `provider` default mode, `anthropic-api` and `anthropic-account` inventories, `CLAUDE_YOLO`, `CLAUDE_CODE_VERSION=2.1.325`, `OPENSPEC_VERSION=2.0.0`, and `/claude-home` layout.
- Fix all five Claude-specific build-context and test mismatches discovered during inspection so both in-session unit suites and post-closure runtime suites run cleanly.
- Bring Claude's documentation (`README.md`, `docs/setup.md`, `AGENTS.md`, `docs/network-contract.md`, `docs/validation.md`) and OpenSpec specs (new `dependency-mirror` + 6 modified capabilities) into sync with `sandbox-ref-37`.
- Complete validation in the working session and record clear post-closure follow-up commands for WSL, native Rocky Linux 9, and Windows hosts.

**Non-Goals:**
- No local edits to any shared file (`launcher/`, `network/`, `setup/`, or `SHARED_TESTS`).
- No copying of reference-only tools (`tools/*`, `tests/test_mirror_validate.py`) or reference-only OpenSpec capabilities (`mirror-validation`, `reference-propagation`, `adoption-runner`, `change-validation`).
- No changes to Claude's base image digest, CLI/OpenSpec version pins, or provider host allowlists.
- No blocking tasks waiting on external hosts or real Anthropic credentials; out-of-session host validation stays in `Follow-up after closure`.

## Decisions

1. **Apply shared files strictly via `tools/propagate.py` with a clean-tree handoff.**
   - *Approach:* `tools/propagate.py` refuses uncommitted or untracked files in the target checkout before creating branch `adopt-sandbox-ref-37`. During implementation, stash the untracked planning directory (`git stash push -u -- openspec/changes/adopt-sandbox-ref-37`), run dry-run and `--apply` from `sandbox-container`, and immediately `git stash pop` onto `adopt-sandbox-ref-37`. Confirm `claude-container.ps1` and `.gitattributes` already match `sandbox-ref-37` byte-for-byte.
   - *Alternative rejected:* Committing the planning directory directly onto `main` before running `propagate.py`, which would leave an unapplied planning commit on `main` if adoption were paused.

2. **Keep the runtime build context self-contained and statically checked.**
   - *Approach:* Add `network/revisions.py` to `Containerfile` `COPY` and `!network/revisions.py` to `.containerignore`. Add `BuildContextTests` (matching `sandbox-container/tests/test_image_pins.py`) to `tests/test_image_pins.py` so missing allowlist entries or uncopied local Python imports in `.`, `network`, and `launcher/engine` fail fast in unit tests. Update `tests/test_runtime.py::test_build_context_excludes_sensitive_and_unrelated_files` to place and allow `network/revisions.py`.
   - *Alternative rejected:* Relying only on runtime builds to catch missing `COPY` / `.containerignore` inputs, which previously allowed a broken proxy/runtime context to slip past unit tests.

3. **Fix every protocol-v2 and `mirror`-mode mismatch in Claude's per-agent tests.**
   - *`tests/test_setup_wrapper.py`:* Update `answers()` so `mirror` omits authentication questions and prompts for the private native egress runtime directory; add saved `'mirror'` mode to `test_managed_real_wrapper_admits_saved_modes_and_preserves_network_overrides` (confirming empty `CLAUDE_CONTAINER_NETWORK=''` selects Claude's `provider` default and asks for setup because saved `mirror` lacks provider policy/profile); update the invalid-override assertion to `'must be offline, mirror, provider, or unrestricted'`.
   - *`tests/test_network_runtime.py`:* Copy `setup/mirrors.py` and `setup/mirror-catalog/` in `setUp()` so the fixture installation matches a real release; update `test_readiness_binds_policy_guard_and_protocol` (`:806`) to mutate `' mux=2'` → `' mux=1'` for `MUX_PROTOCOL = 2`.
   - *`tests/test_setup_runtime.py`:* Assert `enforced revision=abi3-seccomp-mux-v2` (reading `GUARD_REVISION` from `network/revisions.py` or matching the v2 string); mutate `network/proxy.py` by stripping `' tls={ENFORCEMENT}'` from the readiness line and assert the mutated text differs from the original so a future format change cannot silently turn the negative test into a no-op; keep `answers()` consistent with `mirror` mode.
   - *Alternative rejected:* Leaving runtime tests untouched until post-closure `adoption-run.sh` discovers failures on WSL/Rocky 9.

4. **Adapt reference spec deltas to Claude's `provider`-default contract.**
   - *Approach:* Adopt `dependency-mirror` as a new capability matching `sandbox-container`'s full specification (incorporating all three `sandbox-ref-37` reference changes). For `container-launcher`, `container-setup`, and `network-egress`, apply the `mirror`-mode and build-context deltas onto Claude's existing requirement headers while preserving Claude's `provider` default and `CLAUDE_CONTAINER_NETWORK` admission rules. Adopt the `session-container-engine`, `toolchain-library`, and `windows-launcher` deltas verbatim with Claude's names where applicable.
   - *Alternative rejected:* Copying `sandbox-container`'s `offline`-default requirement text verbatim, which would conflict with Claude's `provider` default.

5. **Validate completely in the working session and record explicit post-closure follow-up.**
   - *In-session verification:*
     - Host Python `3.11.2`: `tests.test_reference_copy`, `tests.test_alignment`, `tests.test_image_pins`, `tests.test_wrapper`, `tests.test_setup_wrapper`, `tests.test_dependency_mirror`, `tests.test_mirror_profiles`, and remaining non-runtime shared suites (using a private native `SANDBOX_TEST_TMPDIR` or containerized `0700` tmpfs where `chmod`/private permissions are required).
     - Containerized non-root private `0700` tmpfs sweeps in offline `localhost/docgen:1.0.0` (Python `3.12.3`) for full unit discovery and Rocky Linux 9 (`c7307cfbcff9`, Python `3.9.25`) for Python 3.9 compatibility.
     - Static checks: `bash -n` on tracked shell scripts, `py_compile` on modified Python tests, `git diff --check`, and `openspec validate adopt-sandbox-ref-37 --strict`.
   - *Unavailable in the working session (moved to Follow-up after closure):* `tests/run-runtime.sh` modes (`localhost/claude-code:latest` and `localhost/claude-guard-toolchain:development` absent from the session image store), `tools/shellcheck.sh .`, `tools/powershell.sh .`, `tools/adoption-run.sh`, `tools/mirror-validate.{sh,ps1}`, and Windows PowerShell 5.1 `tools/windows-validate.ps1`.

## Risks / Trade-offs

- **Protocol and runtime image rebuild required for operators** → `sandbox-ref-37` bumps `MUX_PROTOCOL` (1 → 2) and `GUARD_REVISION` (`abi3-seccomp-mux-v1` → `abi3-seccomp-mux-v2`) and adds `network/revisions.py` to `Containerfile`. Stale runtime, proxy, or guard artifacts fail closed before session execution; `README.md`, `docs/setup.md`, and `docs/validation.md` clearly instruct operators to rerun `--container-setup` with image refresh.
- **Real-engine Claude runtime tests (`run-runtime.sh`) cannot run inside the working session** → Mitigated by proving shared-file byte identity with `sandbox-ref-37` (already verified on Rocky 9 `22/0/0`, WSL `21/0/1`, Windows `23/0/1`), statically and synthetically testing every Claude-specific edit in-session, and scheduling `tools/adoption-run.sh` + `tools/mirror-validate.{sh,ps1}` immediately after closure.
- **Cross-repository parity drift** → Updating Claude's row in `docs/network-contract.md` happens in this change; copying Claude's updated row into `sandbox-container` and the other four wrappers is explicitly tracked in Follow-up after closure per `docs/propagation.md` step 4.

## Migration Plan

1. Apply and verify the adoption on branch `adopt-sandbox-ref-37` in the working session.
2. Sync specs, archive `adopt-sandbox-ref-37`, commit, and merge `--no-ff` onto `claude-container/main`.
3. Propagate Claude's updated parity row to `sandbox-container` and sibling wrappers (`codex-container`, `antigravity-container`, `opencode-container`, `pi-container`).
4. Operators pull `main` and rerun `claude-container --container-setup` (or `.\claude-container.ps1 --container-setup` on Windows) refreshing prepared images, then run post-closure `tools/adoption-run.sh`, `tools/mirror-validate.{sh,ps1}`, and `tools/windows-validate.ps1`.
5. **Rollback:** If an issue arises on a host, rerun `--container-setup` from the previous `sandbox-ref-36` commit on `main` (or let setup retain the last working release if activation fails).
