# Design

## Context

The read-only propagation dry run from `sandbox-ref-55` to `sandbox-ref-56` accepted Claude's existing manifest at `22391588aaca1e6d65092c23850324059a534f8a`. It found 24 modified shared files, two new machine helpers, seven regenerated documents, and updates to the Claude and reference adoption cells. The four archived reference changes cover dedicated Podman Machine management, host persistence, detached Podman input, and managed bootstrap qualification.

Claude's profile declares `account` and `api` authentication and uses `/claude-home/.claude` for application state. Its setup guide and existing acceptance cases contain the previous machine selection and manual qualification guidance. The network acceptance fixture already installs qualified files from `SHARED_CODE`.

## Goals / Non-Goals

- Adopt the exact reference bytes and keep Claude's manifest and generated guides verifiable.
- Apply the new desktop defaults directly in the development checkout and retain the existing Claude profile and provider policies.
- Validate the wrapper's own behavior using synthetic state, the approved host mounts, and controlled provider fixtures.

## Decisions

1. **Apply the reference tag as one unit.** From `sandbox-container`, run `python3 -I tools/propagate.py ../claude-container sandbox-ref-55 sandbox-ref-56` and use the same command with `--apply`. The tool verifies a clean adopter and creates `adopt-sandbox-ref-56`. Before apply, preserve the untracked planning directory outside the target working tree and restore it to the adoption branch after the tool runs, including on failure. Verify the SHA-256 manifest against `f364e6913959053be1238eef54938b0b708aeb15`. Merge the functional deltas from the four archived reference changes into the adoption specs using Claude's paths and existing account and API scenarios.

2. **Use host-backed paths in the desktop setup flow.** macOS shares `~/.config/sandboxes` at the same absolute guest path through `virtiofs`. On Windows the PowerShell entry checks the private NTFS ACL and path before WSL translates `%USERPROFILE%\.config\sandboxes` to the guest drive mount. In shared mode, `<host_root>/claude-container/config` maps to `/claude-home/.claude` and the shared OpenSpec directory maps to `/claude-home/.config/openspec`. An isolated profile uses `<host_root>/claude-container/state` as its home. Keeping the release, guard, images and installed toolchains on native guest storage maintains the protected execution path. Recipes and mirror profiles use the shared host directories.

3. **Reuse the fixed qualification gate inside the machine session lifetime.** The desktop entry holds its session lock while the managed restricted launcher validates report identity and runs qualification if needed. The identity still binds the resolved profile, budgets and engine boot. The launcher can reuse a matching report or serialize a new gate for that identity. Podman Machine commands and the qualification helper use detached input. The session receives the caller's terminal or redirected input after successful qualification.

4. **Update Claude-owned integration points.** Use the propagated Markdown for the generated guides. Update `docs/setup.md`, the explanatory sections of `docs/network-contract.md`, and stale desktop guidance in `AGENTS.md` where the dry run or spec review identifies it. Review the thin entries and the runtime installation file list for references to shared helpers. Exercise Claude's basic and advanced setup, activation and failed-candidate rollback in the wrapper's existing test harnesses. Test provider account and API policy selection with synthetic state and controlled endpoints.

## Risks / Trade-offs

- A new guest boot can add latency to the first restricted launch. The fixed gate reports progress on stderr and startup remains blocked if a required check fails.
- Switching a desktop install to the dedicated machine and host root can present a fresh Claude profile. The development workflow uses setup on the selected machine and a deliberate authentication step for any account that needs it.
- Earlier source runs in this session were limited by unavailable runtime images, registry access and tooling. Attempt the target checklist and record concrete results in Claude's validation report. The source's macOS and Windows 11 smoke tests are supporting evidence for the shared code. Full platform verification of the Claude wrapper follows adoption.

## Migration Plan

1. Adopt the tagged files and deploy them from the updated Claude checkout with `--container-setup`. On a fresh Windows host, use `--container-install`.
2. Run the installed command from a project. Check the first restricted launch, the shared state path and the two-session shutdown behavior on the desktop hosts. Use the existing last-working-release behavior if setup fails.
3. When saved toolchains are required on a recreated machine, restore the host recipe snapshots through the post-setup prompt or `--container-toolchain restore`.
