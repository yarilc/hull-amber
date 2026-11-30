# Tasks

Verification for this change runs in the current working session. Record the
outcome of every check supported here and the reason for any unavailable check
in `docs/validation.md`. Out-of-session WSL, native Rocky Linux 9, and Windows
runs follow closure.

## 1. Adopt `sandbox-ref-37` shared files

- [x] 1.1 Stash the untracked `openspec/changes/adopt-sandbox-ref-37/` planning directory cleanly (`git stash push -u -- openspec/changes/adopt-sandbox-ref-37`), run `python3 -I tools/propagate.py ../claude-container sandbox-ref-36 sandbox-ref-37` (dry run) and then `--apply` from `sandbox-container`, and `git stash pop` onto the newly created branch `adopt-sandbox-ref-37`. Verify the applied file counts (33 modified, 10 added, 0 removed), confirm `claude-container.ps1` and `.gitattributes` already match `sandbox-ref-37`, confirm `tests/test_reference_copy.py` pins `sandbox-ref-37` (`be3756828e78aef03770ad8ad9d273051bfe2311`), and verify `python3 -B -m unittest tests.test_reference_copy tests.test_alignment -v` passes.

## 2. Update Claude's build context and per-agent tests

- [x] 2.1 Update `Containerfile` (`COPY network/relay.py network/mux.py network/revisions.py /opt/sandbox-egress/`) and `.containerignore` (add `!network/revisions.py`), port `BuildContextTests` from `sandbox-container/tests/test_image_pins.py` into `tests/test_image_pins.py`, and include `network/revisions.py` in `tests/test_runtime.py::test_build_context_excludes_sensitive_and_unrelated_files`. Verify `python3 -B -m unittest tests.test_image_pins -v` passes and `python3 -B -m py_compile tests/test_runtime.py` succeeds.
- [x] 2.2 Update `tests/test_setup_wrapper.py` to support `mirror` in `answers()` (skipping authentication and prompting for private egress runtime dir), test saved `mirror` mode in `test_managed_real_wrapper_admits_saved_modes_and_preserves_network_overrides` (confirming empty `CLAUDE_CONTAINER_NETWORK` over saved `mirror` falls back to Claude's `provider` default requiring setup), and update the invalid-mode assertion to `must be offline, mirror, provider, or unrestricted`. Verify `tests.test_setup_wrapper` and `tests.test_wrapper` pass on private `0700` storage (in `localhost/docgen:1.0.0` Python `3.12.3` and Rocky 9 `c7307cfbcff9` Python `3.9.25`).
- [x] 2.3 Update `tests/test_network_runtime.py` (`setUp()` copies `setup/mirrors.py` and `setup/mirror-catalog/`; `test_readiness_binds_policy_guard_and_protocol` mutates `mux=2` → `mux=1` for `MUX_PROTOCOL = 2`) and `tests/test_setup_runtime.py` (update guard revision assertion to `abi3-seccomp-mux-v2`, mutate `network/proxy.py` readiness by stripping ` tls={ENFORCEMENT}` with a changed-text assertion, and align `answers()` with `mirror` mode). Verify `python3 -B -m py_compile tests/test_network_runtime.py tests/test_setup_runtime.py` and `python3 -B -m unittest discover -s tests -p 'test_*runtime.py'` discover cleanly without syntax or import errors.

## 3. Update Claude documentation, parity, and validation record

- [x] 3.1 Update `README.md`, `docs/setup.md`, `AGENTS.md`, and `docs/network-contract.md` across all `propagate.py` review points to document `mirror` mode, `/mirror/` coexistence in `provider` mode, `--container-mirror` (catalog `rocky9`/`al2023`, custom profiles, Windows drive paths), `.sandbox-mirrors.json`, client settings (DNF/Maven/PyPI/npm/Cargo/Go), mirror request-visibility disclosure, `MUX_PROTOCOL` v2 / `GUARD_REVISION` v2 image refresh guidance, and the Dependency mirror contract section, while preserving Claude's `provider` default, `CLAUDE_YOLO`, `2.1.325`/`2.0.0` pins, and `anthropic-api`/`anthropic-account` inventories. Verify no `SANDBOX_CONTAINER_` prefix leaked into Claude prose and `git diff --check` passes.
- [x] 3.2 Copy the `Sandbox (reference)` parity row from `sandbox-container/docs/network-contract.md` into `docs/network-contract.md`, update Claude's `Implementation` and `Real enforcement` cells for the `sandbox-ref-37` working-session adoption (preserving all historical rows and other wrappers' rows verbatim), and add the `## Adoption of sandbox-ref-37` record to `docs/validation.md` using the `propagate.py` template (distinguishing in-session verified suites, unavailable real-engine/linter checks with reasons, reference `sandbox-ref-37` multi-host evidence, and pending post-closure follow-up). Verify `docs/network-contract.md` table column counts and `git diff --check`.

## 4. Integration verification in the working session

- [x] 4.1 Run all checks supported in the working session:
  - Host Python `3.11.2`: `tests.test_reference_copy`, `tests.test_alignment`, `tests.test_image_pins`, `tests.test_dependency_mirror`, `tests.test_mirror_profiles` (and any host-runnable modules) plus `bash -n claude-container.sh launcher/core.sh agent/launcher.sh tests/run-runtime.sh`, `git diff --check`, and `openspec validate adopt-sandbox-ref-37 --strict`.
  - Non-root private `0700` tmpfs sweep in `localhost/docgen:1.0.0` (Python `3.12.3`): full unit discovery `python3 -B -m unittest discover -s tests`.
  - Non-root private `0700` tmpfs sweep in Rocky Linux 9 (`c7307cfbcff9`, Python `3.9.25`): `test_mirror_profiles`, `test_dependency_mirror` (non-npm suites), `test_setup`, `test_setup_wrapper`, `test_wrapper`, `test_toolchains`, `test_session`, `test_qualification`, `test_image_pins`, `test_platform`, `test_windows_bootstrap`, `test_windows_enter`, `test_engine`, `test_tls_client_hello`.
  Record exact counts and any environmental skips/exclusions in `docs/validation.md` and confirm zero failures caused by this change.

## Follow-up after closure

- Sync specs, archive `adopt-sandbox-ref-37`, commit on branch `adopt-sandbox-ref-37`, merge `--no-ff` onto `main`, and copy Claude's updated parity row into `sandbox-container`, `codex-container`, `antigravity-container`, `opencode-container`, and `pi-container`.
- On WSL or native Rocky Linux 9 (after refreshing `claude-container --container-setup` images), from `sandbox-container`:
  - `bash tools/shellcheck.sh ../claude-container` and `bash tools/powershell.sh ../claude-container`;
  - `bash tools/adoption-run.sh ../claude-container sandbox-ref-36 sandbox-ref-37`;
  - `bash tools/mirror-validate.sh ../claude-container` (including provider + `/mirror/` coexistence).
- On a Windows host (after rerunning `.\claude-container.ps1 --container-setup` with image refresh), from `sandbox-container`:
  - `.\tools\windows-validate.ps1 -Checkout <Windows claude-container checkout>` on Windows PowerShell 5.1;
  - `.\tools\mirror-validate.ps1 -Checkout <Windows claude-container checkout>` on Windows PowerShell 5.1 and PowerShell 7.
- Record all post-closure results in `docs/validation.md` and `docs/network-contract.md`; open a separate change for any defect discovered during host validation.
