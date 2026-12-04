# Adopt sandbox-ref-57

## Why

Claude uses the `sandbox-ref-56` qualification probe, which mounts the selected CA bundle directly. This path failed with host CA import on the enforcing macOS guest when exercised by Antigravity. The operator verified the staged-CA fix on the same Mac with the updated reference wrapper.

## What Changes

- Adopt the fixed qualification code and the shared regression tests through the planned `sandbox-ref-57` release of the correction merged at `de6648cd649e93309c6261e98ac1391cf0bf141d`.
- On SELinux engines, qualify with a private read-only copy of the selected CA bundle. Bind the measured bytes to the report, preserve the original bundle, and remove the temporary copy after the probe.
- Verify Claude qualification with CA trust enabled and disabled using the adoption checklist and existing Claude acceptance fixtures. Track the native Claude macOS check with host CA import as follow-up.

## Capabilities

### New Capabilities

### Modified Capabilities

- `host-ca-trust` covers the staged CA bundle in Claude's confined qualification probe on SELinux.

## Impact

The adoption updates `network/qualification_records.py`, `tests/test_qualification.py`, the shared-copy manifest, and the rendered adoption metadata. The updated code identity requires fresh evidence for restricted launches on the adopted installation.
