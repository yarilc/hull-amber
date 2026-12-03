# Tasks

**Where checks run:**
- Host Python 3.11 for the checklist's unit entry, with `SANDBOX_TEST_TMPDIR` on a new workspace directory removed afterwards.
- `docgen:1.0.0` for the unit discovery, and the Rocky 9 image (`c7307cfbcff9`) for the Python 3.9 compile.
- The session engine for the runtime modes.
- Independent checks run at the same time, each on a Haiku subagent. Their reports are checked against the logs. A failure caused by the parallel load is rerun alone, and both results are recorded.

## 1. Shared files and entry

- [x] 1.1 Stash this change directory, run `python3 -I ../sandbox-container/tools/propagate.py . sandbox-ref-38 sandbox-ref-54 --apply`, and restore the directory (design D1).

  Verify:
  - the branch is `adopt-sandbox-ref-54`;
  - 36 files modified, 3 added and 12 removed, with the manifest on `sandbox-ref-54` (`c712cd3`);
  - the rendered `README.md` and six guides exist.

- [x] 1.2 Write `claude-container.sh` as the `sandbox-ref-54` reference entry with `sandbox-container` replaced by `claude-container`. Verify that it differs from the mapped reference entry in nothing, and that `bash -n` passes.

## 2. Documentation

- [x] 2.1 Map each `##` section of the old `README.md` (from `HEAD`) to where its content lives after the render (design D2). Write `agent/readme-notes.md` with the Claude-specific facts that have no other home. Re-render with `python3 -I ../sandbox-container/tools/render_docs.py --target . --tag sandbox-ref-54`.

  Verify that `--check` passes and that the rendered `README.md` includes the notes.

- [x] 2.2 Update `AGENTS.md` (design D4):
  - the macOS entry paragraph;
  - the platform sentence with Apple Silicon aarch64;
  - no `setup/mirror-catalog/`;
  - "Testing Guidelines" opening with the adoption checklist and the wrapper's own modules.

  Check the 17 review lines of the plan, and update `docs/network-contract.md:231` to the reference's coverage.

## 3. Narrow perimeter

- [x] 3.1 In `tests/run-runtime.sh`, make `--wrapper` run `test_wrapper.py` only. Verify that `migration_notes()` of `../sandbox-container/tools/propagate.py` returns no line for this checkout.

- [x] 3.2 In `tests/test_network_runtime.py` (design D4):
  - keep the five cases the map keeps for Claude, `test_provider_uses_real_proxy_and_cleans_resources` (instantiated by `tests/test_guard.py`), and the helpers they and `tests/test_guard.py` use;
  - remove the other 18 reference-covered cases, the obsolete catalog case and the helpers only they used;
  - install every path of `qualification_records.SHARED_CODE`;
  - give the workspace a random suffix.

  Verify that the module and `test_guard` import in Docgen, and that the Python 3.9 compile passes.

- [x] 3.3 In `tests/test_runtime.py`: random workspace suffixes in both classes, the session-engine listing on the run's prefix, and `TMPDIR` on the native volume in `RuntimeTests` (design D4). Verify the Python 3.9 compile.

## 4. Images and verification

- [x] 4.1 Build `localhost/claude-guard-toolchain:development` from `network/guard-build.Containerfile` and `localhost/claude-code:latest` with `--container-build` (design D5). Record their IDs, or the reason they could not be built.

- [x] 4.2 Run the static and unit checks of design D6:
  - `git diff --check`;
  - `bash -n claude-container.sh agent/launcher.sh launcher/core.sh`;
  - `bash ../sandbox-container/tools/shellcheck.sh .`;
  - the render check;
  - the checklist's unit entry on the host;
  - Claude's unit discovery in Docgen;
  - `openspec validate adopt-sandbox-ref-54`, and `--strict` with only the inherited warning.

- [x] 4.3 Run the checklist's runtime modes in two waves on Haiku subagents: `--qualification`, `--network` and the default mode, then `--wrapper` and `--setup-runtime`. Rerun alone any failure caused by the parallel load.

## 5. Record

- [x] 5.1 Add the section `## Adoption of sandbox-ref-54: <date>` at the end of `docs/validation.md`:
  - the plan's summary and the checklist with `map sha256`;
  - each command's result;
  - the README section map;
  - the image IDs and the parallel load;
  - the unavailable checks with their reason;
  - the follow-up as pending.

  Add this adoption's results to Claude's "Real enforcement" parity cell (design D7).

## Follow-up after closure

- On WSL and on the native Linux host, with the release: `bash tools/adoption-run.sh ../claude-container sandbox-ref-38 sandbox-ref-54` from `sandbox-container`.
- On Windows PowerShell 5.1: `.\tools\windows-validate.ps1 -Checkout <the Windows checkout>`.
- On Apple Silicon with rootless libkrun: setup and launch through the Darwin dispatch, with the `docs/macos.md` checklist.
- After the five adoptions: copy Claude's parity row into `sandbox-container` and the other wrappers.

## Workflow follow-up

- Sync the specs, archive the change, commit on `adopt-sandbox-ref-54` and merge into `main` when the operator asks.
