# Tasks

Verification for this change runs in the current working session. Record the
outcome of every check supported here and the reason for any unavailable check
in `docs/validation.md`. Out-of-session WSL, native Rocky Linux 9, and Windows
runs follow closure.

## 1. Adopt `sandbox-ref-38` shared files

- [x] 1.1 Stash the untracked `openspec/changes/adopt-sandbox-ref-38/` planning directory cleanly (`git stash push -u -- openspec/changes/adopt-sandbox-ref-38`), run `python3 -I tools/propagate.py ../claude-container sandbox-ref-37 sandbox-ref-38 --apply` from `sandbox-container`, and `git stash pop` onto the newly created branch `adopt-sandbox-ref-38`. Verify the applied file counts (13 modified, 4 added, 0 removed), confirm `tests/test_reference_copy.py` pins `sandbox-ref-38` (`8f5495a6a12b4698e106ebdf0103dafed30811a4`), and verify `python3 -B -m unittest tests.test_reference_copy tests.test_alignment tests.test_image_pins -v` passes.

## 2. Update Claude documentation, parity, and validation record

- [x] 2.1 Update `docs/setup.md` (`Dependency mirror profiles`) to document optional Go `sumdb` origins (including `https://sum.golang.org/`, local HTTP `200` on `/sumdb/sum.golang.org/supported`, UTF-8 `latest` verification, narrow `module_prefixes` strict-ancestor `404` probes, and a sample Go profile), the four opt-in public language mirror catalog profiles (`maven-central`, `pypi`, `npm`, `crates-io`), silent omission of uninstalled default-toolchain `registries`, and refreshing existing catalog toolchains with `claude-container --container-toolchain add <name>`. Verify zero `SANDBOX_CONTAINER_` prefix leaks into Claude prose and `git diff --check` passes.
- [x] 2.2 Copy the updated `Sandbox (reference)` parity row from `sandbox-container/docs/network-contract.md` into `docs/network-contract.md`, update Claude's `Real enforcement` cell (recording the verified `sandbox-ref-37` Windows 11 PowerShell 7 run and the `sandbox-ref-38` working-session adoption results while keeping all historical entries and other wrappers' rows verbatim), and append `## Adoption of sandbox-ref-38: 2026-11-30` to `docs/validation.md` using the `propagate.py` template. Verify `docs/network-contract.md` table column counts and `git diff --check`.

## 3. Integration verification in the working session

- [x] 3.1 Run all checks supported in the working session and record exact counts in `docs/validation.md`:
  - Host Python `3.11.2`: `tests.test_reference_copy`, `tests.test_alignment`, `tests.test_image_pins`, `tests.test_dependency_mirror` (with real `npm`), plus `bash -n claude-container.sh launcher/core.sh agent/launcher.sh tests/run-runtime.sh`, `py_compile`, `git diff --check`, and `openspec validate adopt-sandbox-ref-38 --strict`.
  - Non-root private `0700` tmpfs sweep in `localhost/docgen:1.0.0` (Python `3.12.3`, `HOME=/sandbox-test-tmp/home`, `umask 022`): full unit discovery `python3 -B -m unittest discover -s tests`.
  - Non-root private `0700` tmpfs sweep in Rocky Linux 9 (`c7307cfbcff9`, Python `3.9.25`, `HOME=/sandbox-test-tmp/home`, `umask 022`): `test_mirror_profiles`, `test_dependency_mirror` (non-confined suites), `test_toolchains`, `test_setup`, `test_setup_wrapper`, `test_wrapper`, `test_session`, `test_qualification`, `test_image_pins`, `test_platform`, `test_windows_bootstrap`, `test_windows_enter`, `test_engine`, `test_tls_client_hello`.
  Confirm zero failures caused by this change and document unavailable real-engine/linter checks (`--setup`, `--setup-runtime`, `--qualification`, `shellcheck.sh`, `powershell.sh`) with reasons.

## Follow-up after closure

- Sync `dependency-mirror` and `toolchain-library` specs, archive `adopt-sandbox-ref-38`, commit on branch `adopt-sandbox-ref-38`, merge `--no-ff` onto `main`, and copy Claude's updated parity row into `sandbox-container`, `codex-container`, `antigravity-container`, `opencode-container`, and `pi-container`.
- on WSL or the native Linux host, from sandbox-container: `bash tools/adoption-run.sh /mnt/d/Workspace/sandboxes/claude-container sandbox-ref-37 sandbox-ref-38`
- On WSL or native Rocky Linux 9 (after refreshing `claude-container --container-setup` images), from `sandbox-container`: `bash tools/shellcheck.sh ../claude-container`, `bash tools/powershell.sh ../claude-container`, and `bash tools/mirror-validate.sh ../claude-container` (including live `go get` and `provider` + `/mirror/` coexistence).
- On a Windows host (after running `.\claude-container.ps1 --container-install` / `--container-setup` with image refresh), from `sandbox-container`: `.\tools\mirror-validate.ps1 -Checkout <the Windows claude-container checkout>` on PowerShell 5.1 and PowerShell 7, plus live Go smoke test in `provider` mode with `go-public` rev `2`.
