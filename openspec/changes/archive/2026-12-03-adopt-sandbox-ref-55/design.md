# Design

## Context

The Claude manifest pins `sandbox-ref-54` at `c712cd3b3eff0175f8ba767ebc940c52bdeb98f2`. The reference tag `sandbox-ref-55` resolves to `22391588aaca1e6d65092c23850324059a534f8a`. The local reference repository contains both commits and the new tag, but lacks the old tag ref. The read-only propagation dry run succeeded from a disposable reference clone with the old tag name recreated at the manifest's exact commit.

## Goals / Non-Goals

**Goals**

- Preserve byte-for-byte reference alignment, coupled with the new manifest and rendered guides.
- Exercise the commands with Claude's real profile and controlled fixtures, without using real credentials.

**Non-goals**

- Changes to Claude's image recipe, provider host policy, profile, launch permissions or authentication methods.
- Real account operations from the working session.

## Decisions

1. **Run the reference tool on the exact tag pair.** Use `python3 -I tools/propagate.py <claude-checkout> sandbox-ref-54 sandbox-ref-55` and then `--apply`. If the old ref is still unavailable, repeat the verified disposable-clone procedure. Use a clean target when applying. If the planning directory is the only untracked change, hold it temporarily outside the target, restore it on every exit and continue on the branch that the tool creates. Preserve any unrelated changes by using a clean worktree when needed. This retains the tool's pin, clean-tree and byte-alignment checks.
2. **Adopt in scope and update Claude-owned paths separately.** The dry run selects nine files in the Bash, guest and Windows entry layers, shared setup and shared tests. It selects no added or removed shared files and prints no outstanding wrapper-runner migration. Claude's runtime tests already stage CA copies on native identical-path storage. Update the handwritten setup and network docs for the new prompts and acknowledgement semantics. The tool renders the README, macOS and Windows guides from reference templates and Claude's inputs.
3. **Split acceptance coverage by purpose.** Move Claude PTY cases that select modes, custom native paths, optional login or maintenance choices to the advanced command. Use the actual protected installation's acknowledgement state when answering first-use prompts. The provider rerun of an existing installation must skip the notice even when a deliberately failing candidate is tested. Add basic PTY coverage for Claude's account default, permission bypass, fixed budget prompts and the absence of an optional login question. Keep fake-engine and synthetic credential inputs.
4. **Use the emitted adoption checklist.** Verify the exact bytes and tag with the manifest, check Claude alignment and run the wrapper's selected session modes. Run independent tests in parallel on isolated state. Execute modes sharing engine resources with coordination and rerun interference failures alone. Record unsupported runtime or platform checks in the validation log.

## Risks / Trade-offs

- The basic command changes previously customized choices such as network mode and budgets on rerun. Document the effective defaults and name the advanced command for customized installations.
- A clean-tree failure during apply can be caused by the new planning directory. Preserve that directory and rerun the tool from a clean target.
- Basic setup refreshes images even if the previous release was usable. Cover failed refresh and validation with the previous release still selected.

## Migration Plan

Move Claude's reference pin from `sandbox-ref-54` to `sandbox-ref-55`. The already-installed command gains the new behavior when setup runs from the updated checkout. Existing protected preferences remain readable, and the first provider or mirror acknowledgement is recorded by either workflow. A failed candidate leaves the previous release selected. Host and authenticated validation follow closure.
