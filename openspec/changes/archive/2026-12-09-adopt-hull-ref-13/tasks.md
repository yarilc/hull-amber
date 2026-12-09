# Tasks

## 1. Adopt the reference tag

- [x] 1.1 Dry run and apply `tools/propagate.py ../hull-amber hull-ref-12
      hull-ref-13`, review the plan's `review:` lines and fix only the
      hand-written lists made stale by the added shared files.
- [x] 1.2 Move the `agent_help` text to `agent/help.txt`, remove the hook,
      re-render `help/` and the guides with `tools/render_docs.py --tag
      hull-ref-13`, and verify with `--check`.
- [x] 1.3 Remove the bundled OpenSpec packaging from `Containerfile` and
      update the image-pin, image-smoke and runtime tests to assert it is
      absent. Remove the shared `.config/openspec` directory from
      `agent/profile.json` and `agent/launcher.sh`.
- [x] 1.4 Create this change, fill its proposal, design, tasks and the delta
      specs of the applicable reference changes, validate it strictly and
      archive it to synchronize the main specs.

## 2. Verify the adoption in the working session

- [x] 2.1 Run the propagation checklist: the reference-copy, alignment and
      agent-profile unit triad, `tools/legacy-names.py`, the tagged render
      check, `git diff --check` and `bash -n` on the changed entry scripts and
      agent part.
- [x] 2.2 Run the wrapper-specific suites that exercise the migrated files
      (`test_image_pins`, `test_wrapper`, `test_setup_wrapper`,
      `test_reference_copy`, `test_alignment`, `test_agent_profile`), strict
      main-spec validation and the availability probes for the runner modes.
- [x] 2.3 Record every command, result, checklist-map digest, reference
      evidence and pending follow-up in `docs/validation.md` under
      "Adoption of `hull-ref-13`".

## Follow-up after closure

- On WSL or the native Linux host, from `hull-core`:
  `bash tools/adoption-run.sh /Volumes/SSD1/Workspace/sandboxes/hull-amber hull-ref-12 hull-ref-13`.
- Copy the Darwin dispatch from the reference Bash entry into the wrapper Bash
  entry, then verify setup and launch on Apple Silicon with rootless libkrun
  using the `docs/macos.md` checklist.
- On a Windows host, from `hull-core`:
  `.\tools\windows-validate.ps1 -Checkout <the Windows checkout>`, on Windows
  PowerShell 5.1.
