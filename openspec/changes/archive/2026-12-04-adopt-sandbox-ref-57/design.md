# Design

## Context

Claude pins `sandbox-ref-56`. A dry run against the CA fix merge using a disposable reference clone and a temporary `sandbox-ref-57` tag found two shared updates, the manifest change, two parity table cells, and a regenerated README. The source change is archived as `2026-12-04-fix-selinux-qualification-ca` and the operator's successful macOS reference smoke is in the source validation record.

## Goals and scope

Deliver the staged-CA qualification probe as a byte-identical adoption. Keep the existing Claude provider policy and image inputs as the basis for validation.

## Decisions

1. **Verify the reference release before applying.** The planned tag is `sandbox-ref-57`. If it is absent at implementation time, complete the reference tag checklist against `sandbox-ref-56` and prepare the annotated tag for the CA fix. Pin the resolved release commit in Claude's manifest. The preview used `de6648cd649e93309c6261e98ac1391cf0bf141d`. A later release-metadata commit is suitable if both shared files still match that merge and the adoption contains only the intended shared changes.
2. **Apply the exact shared copy.** From `sandbox-container`, run `python3 -I tools/propagate.py ../claude-container sandbox-ref-56 sandbox-ref-57`, then repeat with `--apply`. Temporarily hold the active planning directory outside the target working tree if required for a clean target, and restore it on success or failure. The tool updates the manifest, README and parity cells. The `host-ca-trust` delta comes from the source archive.
3. **Use the existing CA checks.** The source regression tests exercise staging and read-only mounts, no mount with CA trust disabled, cleanup and digest measurement. Use the source record for shared fixture-only evidence. The Claude gate runner exercises the installed wrapper and its profile. When the runtime prerequisites are available, reuse the existing setup acceptance with CA enabled and the runtime CA mount test for enabled and disabled trust.

## Risks and trade-offs

- The fix changes the protected qualification identity. Re-run setup from the adopted checkout and allow the updated installation to qualify the effective settings. Setup retains its previous working release if the candidate fails.
- The previous Claude session lacked the runtime and guard toolchain images. Record actual runner results and the missing prerequisites if they recur. Validate the enforcing macOS guest with the Claude wrapper after adoption.

## Migration plan

Install the adopted copy with `--container-setup`. On the Mac select host CA import to validate the fixed path, then launch through the installed command from a project directory on a fresh machine boot. Record this as Claude acceptance alongside the source operator's result.
