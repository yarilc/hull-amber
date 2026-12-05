# Proposal

## Why

The workspace change `rename-to-hull` renames the launcher family to hull, and `hull-core` released the renamed shared components as `hull-ref-1`. This wrapper, which runs Claude Code, becomes `hull-amber`. It adopts that release and renames its own identity in the same change.

## What Changes

- Adopt `hull-ref-1` from `sandbox-ref-58` through `tools/propagate.py`: the shared files, the manifest (`hull-ref-1`, sibling `hull-core`), the rendered README and guides, and the parity cells.
- **BREAKING** Rename the wrapper's own identity:
  - entry scripts `hull-amber.sh` and `hull-amber.ps1`, command `hull-amber`;
  - prefix `HULL_AMBER`, labels `io.hull-amber`;
  - images `localhost/hull-amber`, `-egress`, `-guard-toolchain` and `-engine`, and state `hull-amber-egress`;
  - session home `/hull-home`;
  - approval bypass `HULL_AMBER_YOLO`, which replaces `CLAUDE_YOLO`;
  - `identifiers` lead with `hull-amber` and `hull_amber`.
- Declare the harness (`Claude Code`, vendor `Anthropic`) in the profile. The README renders the product title and the non-affiliation notice from it.
- Keep the Claude Code names that working with the harness requires: the `claude` command, `CLAUDE_CONFIG_DIR`, `.claude`, `CLAUDE_CODE_*` and `ANTHROPIC_*` variables, and the policy profiles and hosts.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

The renamed names in 100 requirements of these capabilities: `container-isolation`, `container-launcher`, `container-setup`, `dependency-mirror`, `host-ca-trust`, `macos-launcher`, `network-egress`, `persistent-state`, `runtime-image`, `session-container-engine`, `shared-launcher`, `toolchain-library`, `windows-installation`, `windows-launcher` and `workspace-mounts`.

## Impact

Profile, agent launcher part, entry scripts, `Containerfile`, docs, `AGENTS.md`, per-wrapper tests and specs. Existing `claude-container` installations, images and state stay untouched; the operator sets up `hull-amber` afresh.
