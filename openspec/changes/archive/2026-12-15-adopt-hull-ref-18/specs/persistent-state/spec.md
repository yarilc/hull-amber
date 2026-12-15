# persistent-state Delta

## MODIFIED Requirements

### Requirement: Explicit isolated application home
A nonempty `HULL_AMBER_STATE_DIR` SHALL select a dedicated writable home at `/hull-home`, containing Claude state, toolchain state, and other home data, while overlaying `/hull-home/.cache` and `/hull-home/.npm` with `noexec` guest project-cache subdirectories so caches stay off host storage. The wrapper SHALL NOT add shared host Claude configuration or toolchain state mounts in this mode. A simultaneous nonempty host `CLAUDE_CONFIG_DIR` SHALL fail with an actionable conflict error before image operations or launch. When running through the macOS or Windows Podman Machine entry with a host sandbox data root active, the default isolated home path proposed by setup SHALL be `<host_root>/<wrapper>/state`.

#### Scenario: Fresh isolated profile
- **WHEN** a dedicated state directory is selected and host `CLAUDE_CONFIG_DIR` is unset or empty
- **THEN** the container uses `HOME=/hull-home` and `CLAUDE_CONFIG_DIR=/hull-home/.claude` with configuration persisted under the selected directory
- **AND** writes to `/hull-home/.cache` and `/hull-home/.npm` land on guest cache storage rather than the host state directory
- **AND** the wrapper adds no shared host configuration mounts or automatic imports

#### Scenario: Conflicting profile controls
- **WHEN** dedicated state and a nonempty host `CLAUDE_CONFIG_DIR` are both selected
- **THEN** startup fails before image operations with instructions to select one state mode

#### Scenario: Podman Machine isolated state persists on host
- **WHEN** isolated state is selected during setup through the macOS or Windows entry
- **THEN** the default isolated state directory is `<host_root>/<wrapper>/state` under the host's `~/.config/hull/`
- **AND** its contents persist on the host if the Podman Machine is later recreated

### Requirement: Read-only state
`HULL_AMBER_READONLY_STATE`, a boolean (`1`, `true`, `yes`; empty, `0`, `false`, `no`), SHALL mount the Claude configuration directory, every shared directory and existing declared toolchain state directories read-only below the guest scratch `/hull-home`. They SHALL come from shared state (including host-backed `<host_root>/shared/<relative>` and the toolchain state area when active) or from the isolated home. The launcher SHALL NOT create them, check their owner or privacy, or pass them to restricted preparation as writable. Missing toolchain state directories SHALL be skipped; the isolated home itself SHALL NOT be mounted. In read-only state mode, `/hull-cache` and profile `cache_dirs` SHALL use per-session guest scratch instead of persistent project caches.

#### Scenario: Read-only shared state
- **WHEN** `HULL_AMBER_READONLY_STATE=1` is set, `~/.claude` exists and a registered `openspec` toolchain declares `.config/openspec` with state under `~/.config/hull-toolchain-state/openspec/.config/openspec`
- **THEN** the session sees the Claude configuration and that toolchain state read-only and writes there fail
- **AND** `/hull-cache` is backed by ephemeral per-session scratch without mutating persistent project cache

#### Scenario: Read-only host-backed shared state on Podman Machine
- **WHEN** `HULL_AMBER_READONLY_STATE=1` is set on a macOS or Windows Podman Machine launch with `<host_root>` active and `<host_root>/<wrapper>/config`, `<host_root>/shared/<relative>` and `<host_root>/shared/.config/hull-toolchain-state/openspec/.config/openspec` exist
- **THEN** the launcher mounts those host-backed directories read-only below the guest scratch `/hull-home` without creating missing directories or treating them as writable

#### Scenario: Read-only isolated toolchain state
- **WHEN** read-only state is selected with an isolated home and a registered `openspec` toolchain declares `.config/openspec` that exists within that home
- **THEN** the launcher mounts that directory read-only at `/hull-home/.config/openspec` below the guest scratch session home

#### Scenario: Read-only toolchain state escapes the isolated home
- **WHEN** read-only state is selected with an isolated home and a declared toolchain state path resolves outside that home
- **THEN** the launcher rejects the launch

#### Scenario: Missing toolchain state is skipped
- **WHEN** read-only state is selected and a declared toolchain state directory does not exist
- **THEN** the launcher skips that directory without creating it and still mounts the existing read-only state

#### Scenario: Missing state
- **WHEN** read-only state is selected and a configuration directory does not exist
- **THEN** the launch stops before the engine and names the missing directory

#### Scenario: Inaccessible read-only state
- **WHEN** read-only state is selected and a configuration directory exists but the caller cannot enter it
- **THEN** the launch stops before image operations with a prefixed error naming that directory, without a shell error

### Requirement: Compatible shared state by default
With `HULL_AMBER_STATE_DIR` unset or empty, the wrapper SHALL mount `${CLAUDE_CONFIG_DIR:-$HOME/.claude}` (or `<host_root>/<wrapper>/config` when a host sandbox data directory is active and no override is set) read/write at `/hull-home/.claude`, below a fresh per-session guest scratch `/hull-home`. Other home content, except toolchain state, profile `cache_dirs`, and opted-in read-only `.agents`, SHALL disappear with the session, without creating unused host cache or share directories.

#### Scenario: Existing default profile
- **WHEN** no state or Claude configuration override is selected on native Linux
- **THEN** host `~/.claude` is the shared persistent source

#### Scenario: Host-backed shared profile on Podman Machine
- **WHEN** no override is selected and the session launches through the macOS or Windows entry with `<host_root>` active
- **THEN** `<host_root>/<wrapper>/config` supplies Claude's configuration and credentials
- **AND** they remain available after recreating the Podman Machine

#### Scenario: Custom shared Claude directory
- **WHEN** `CLAUDE_CONFIG_DIR` names a custom directory and isolated state is not selected
- **THEN** that directory supplies Claude state and no host OpenSpec directory is mounted

#### Scenario: Host OpenSpec configuration is not shared
- **WHEN** the host has `~/.config/openspec` and a shared-state session starts
- **THEN** the session has no mount from that directory
- **AND** `/hull-home/.config/openspec` persists only when an installed toolchain declares it as state

#### Scenario: Ephemeral home content
- **WHEN** a shared-state session writes a file directly in `/hull-home`
- **THEN** the write lands on per-session guest scratch (not host storage and not RAM `tmpfs`) and the file is absent in the next session
