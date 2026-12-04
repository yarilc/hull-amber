# Tasks

## 1. Prepare and adopt the reference tag

- [x] 1.1 Resolve `sandbox-ref-57` in `sandbox-container`. If it is absent, run the checks selected by `python3 -I tools/select-tests.py --tag sandbox-ref-56`, record the results and macOS reference smoke under the release entry, and create the annotated reference tag. Verify the tag includes the merged CA fix and the two shared files match `de6648cd649e93309c6261e98ac1391cf0bf141d`.
- [x] 1.2 From the reference checkout run the propagation dry run, apply `sandbox-ref-56` to `sandbox-ref-57`, and restore the active planning directory if it had to be moved. Confirm the only shared updates are `network/qualification_records.py` and `tests/test_qualification.py`. Verify the new manifest and alignment with `tests.test_reference_copy`, `tests.test_alignment`, and `tests.test_agent_profile` using private test storage, and verify the regenerated guides with the tagged renderer.

## 2. Verify Claude qualification with CA trust

- [x] 2.1 Read the adopted propagation checklist and run `bash tests/run-runtime.sh --qualification`. When the required images and engine are available, also run `bash tests/run-runtime.sh --setup-runtime -k fresh_provider_new_terminal` and `bash tests/run-runtime.sh -k ca_mount_and_environment`. Check the CA-enabled setup and read-only CA mount as well as the trust-disabled path. Record results, shared prerequisites, unavailable modes and map SHA-256 `f124dcd8048337ee3be59f9bd09a2c22206f56bb2c7fb809929868ab1091155b` in `docs/validation.md`. Run independent checks in parallel with fast economical models where available and serialize modes that share engine resources. Run strict OpenSpec validation and `git diff --check`.

## Follow-up after closure

- On WSL or native Linux, run `bash tools/adoption-run.sh ../claude-container sandbox-ref-56 sandbox-ref-57` from `sandbox-container`.
- The operator reported a passing macOS smoke test of the adopted Claude wrapper. See `docs/validation.md`.
