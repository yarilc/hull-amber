# Tasks

## 1. Adopt the tagged shared files and update guidance

- [x] 1.1 Run the dry run for `sandbox-ref-55` to `sandbox-ref-56` from `sandbox-container`, preserve the proposal files while giving the propagation tool a clean target, and apply the tag. Verify the 24 updates, the two new machine helpers, and the manifest pin to `f364e6913959053be1238eef54938b0b708aeb15` with `tests.test_reference_copy`, `tests.test_alignment`, and `tests.test_agent_profile`.
- [x] 1.2 Review the dry run's thin-entry and runtime file-list references. Update the Claude-owned setup and network guidance and any stale desktop instructions. Verify the tagged renderer reproduces the generated guides and that the guidance covers the dedicated machine, host state and recovery paths, CA selection, optional toolchain restore, and qualification during managed launch.

## 2. Verify Claude-specific setup and qualification

- [x] 2.1 Update Claude-owned setup acceptance fixtures for any changed defaults or messages. Run `tests.test_setup_wrapper` and the applicable cases in `--setup-runtime`. Verify the basic provider/account default, saved API and advanced options, one-time acknowledgement, effective budgets, CA handling, and successful activation or preservation of the prior release after a failed update.
- [x] 2.2 Verify a managed Claude launch with missing qualification evidence and a second launch with a matching report. Exercise the fixed gate for the selected provider policy using synthetic account and API fixtures, application input after qualification, and refusal before application startup when the gate fails. Use the wrapper's installed-release, qualification and network tests. Verify the network runtime fixture still installs every file from `SHARED_CODE`.

## 3. Run and record the adoption checklist

- [x] 3.1 Run the propagation checklist using private test storage. In addition to its three host unit modules, run `bash tests/run-runtime.sh --setup-runtime`, `--qualification`, `--wrapper`, the default mode and `--network` when the selected images and engine are available. Parallelize independent checks with fast, economical models where available and serialize checks that contend for the same engine. Record commands, results, shared-engine use, unavailable prerequisites, and map SHA-256 `f124dcd8048337ee3be59f9bd09a2c22206f56bb2c7fb809929868ab1091155b` in `docs/validation.md`. Run strict OpenSpec change validation and `git diff --check`.

## Follow-up after closure

- On WSL or native Linux, run `bash tools/adoption-run.sh ../claude-container sandbox-ref-55 sandbox-ref-56` from `sandbox-container`.
- The macOS operator smoke passed setup, first launch, model interaction, host configuration persistence and single-session shutdown. On Apple Silicon with rootless `libkrun`, check that two overlapping Claude sessions keep the machine running until the last session exits.
- On Windows PowerShell 5.1 and 7, repeat the cold-launch and persistence checks with the WSL Podman Machine. Verify `%USERPROFILE%\.config\sandboxes\claude-container\config\` and run `tools/windows-validate.ps1 -Checkout <the Windows checkout>` from the reference.
- On both platforms, exercise setup from retained host preferences after machine recreation and restore a saved toolchain when a suitable fixture is available.
