# Tasks

## 1. Adopt the reference files

- [x] 1.1 Run the dry run and apply for `sandbox-ref-54` to `sandbox-ref-55` from the exact reference commits. Preserve the planning artifacts while providing a clean target to the tool. Verify that the nine planned shared files match the tag and `tests/test_reference_copy.py` pins `22391588aaca1e6d65092c23850324059a534f8a`.
- [x] 1.2 Update the Claude-owned setup guide and the network contract's first-use acknowledgement text. Verify the docs describe both switches, the provider/account defaults, the installed Windows command and guest CA paths, and that the generated guides match the reference renderer.

## 2. Adapt Claude-owned acceptance tests

- [x] 2.1 Update `tests/test_setup_wrapper.py` so the existing configurable PTY cases invoke advanced setup and both setup flags are tested for standalone and help behavior. Add a basic PTY case covering provider/account, Claude YOLO, the short prompt sequence and first-use acknowledgement reuse. Run the wrapper setup suite against synthetic engine and home state.
- [x] 2.2 Update `tests/test_setup_runtime.py` to invoke advanced setup when driving the full questionnaire and to answer provider or mirror notices only when due. Verify the provider rerun, failed candidate rollback, optional login handling and offline/unrestricted selections. Keep the existing identical-path CA staging in runtime tests and exercise the CA mount case where the engine is available.

## 3. Validate and record the adoption

- [x] 3.1 Run the propagation checklist and record its commands, map digest and results in `docs/validation.md`. Run `tests.test_reference_copy`, `tests.test_alignment` and `tests.test_agent_profile` with private test storage, and run `--setup-runtime`, `--qualification`, `--wrapper`, the default runner and `--network` when their images and engine are available. Run independent checks concurrently and delegate to fast, economical models where available. Record concrete session limitations, including unavailable images or host tools, and keep real-platform evidence separate. Run strict OpenSpec validation and `git diff --check`.

## Follow-up after closure

- Run `bash tools/adoption-run.sh ../claude-container sandbox-ref-54 sandbox-ref-55` from the reference repository on a supported WSL or native Linux host.
- Verify setup and launch on an Apple Silicon rootless Podman Machine with the macOS guide checklist.
- Run `.\tools\windows-validate.ps1 -Checkout <the Windows checkout>` from the reference on Windows PowerShell 5.1.
