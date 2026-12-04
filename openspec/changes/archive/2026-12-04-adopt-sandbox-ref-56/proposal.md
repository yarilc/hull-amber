# Adopt sandbox-ref-56

## Why

Claude Container adopts `sandbox-ref-55`. The current reference release manages the Podman Machine lifecycle, retains wrapper data on the host, and qualifies managed restricted sessions on the current boot before opening them.

## What Changes

- Adopt the 24 changed and two added shared files from `sandbox-ref-56` (commit `f364e6913959053be1238eef54938b0b708aeb15`) through the reference propagation tool. Update the copy manifest and regenerate the Claude guides from the tagged templates.
- **BREAKING** Make `sandboxes` the default dedicated Podman Machine on macOS and Windows. Setup can provision it, the first invocation starts it, and the last session stops it. Podman Machine commands run with closed input, leaving the terminal available for the setup questionnaire or session.
- **BREAKING** Use the platform's host sandbox directory for Claude configuration and state, portable preferences, dependency mirror profiles and saved toolchain recipes. The managed release, guard, images and installed toolchains remain on native guest storage.
- Qualify managed restricted sessions automatically when their effective settings or boot lack a reusable report. Keep explicit qualification available for diagnostics and manually prepared installations.
- Adopt the new defaults directly during development. Verify Claude provider account and API flows, activation, host persistence, and normal terminal and input behavior using the wrapper's acceptance checks.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `container-launcher` — Obtain current qualification during managed restricted startup.
- `container-setup` — Use dedicated-machine defaults, host preference recovery, and post-activation toolchain restore.
- `dependency-mirror` — Store and share mirror profiles on the host of the dedicated machine.
- `macos-launcher` — Provision and manage the dedicated machine, hand off host state, and qualify new guest boots.
- `network-egress` — Bind qualification to the effective Claude profile and policy during managed startup.
- `persistent-state` — Back shared configuration and isolated homes with protected host directories.
- `toolchain-library` — Persist normalized recipes and restore missing toolchains to guest storage.
- `windows-installation` — Provision the dedicated machine during installation and preserve it during uninstall.
- `windows-launcher` — Manage the WSL machine lifecycle, verify host data permissions, and qualify through the managed guest bootstrap.

## Impact

The adoption updates shared launch and setup code, the reference manifest, Claude-owned specs, setup guidance and acceptance tests. It uses Claude's existing data-only profile and provider policies for account and API modes. Existing users activate the new behavior through setup from the updated installation.
