## MODIFIED Requirements

### Requirement: Explicit isolated application home
A nonempty `HULL_AMBER_STATE_DIR` SHALL select a dedicated writable home at `/hull-home`, containing Claude state, toolchain state, caches, and other home data. The wrapper SHALL NOT add shared host Claude configuration or toolchain state mounts in this mode. A simultaneous nonempty host `CLAUDE_CONFIG_DIR` SHALL fail with an actionable conflict error before image operations or launch. When running through the macOS or Windows Podman Machine entry with a host sandbox data root active, the default isolated home path proposed by setup SHALL be `<host_root>/<wrapper>/state`.

#### Scenario: Fresh isolated profile
- **WHEN** a dedicated state directory is selected and host `CLAUDE_CONFIG_DIR` is unset or empty
- **THEN** the container uses `HOME=/hull-home` and `CLAUDE_CONFIG_DIR=/hull-home/.claude` with configuration persisted under the selected directory
- **AND** the wrapper adds no shared host configuration mounts or automatic imports

#### Scenario: Conflicting profile controls
- **WHEN** dedicated state and a nonempty host `CLAUDE_CONFIG_DIR` are both selected
- **THEN** startup fails before image operations with instructions to select one state mode

#### Scenario: Podman Machine isolated state persists on host
- **WHEN** isolated state is selected during setup through the macOS or Windows entry
- **THEN** the default isolated state directory is `<host_root>/<wrapper>/state` under the host's `~/.config/hull/`
- **AND** its contents persist on the host if the Podman Machine is later recreated

### Requirement: Resolved state paths and isolation scope
The wrapper SHALL resolve state sources to physical absolute paths. `HULL_AMBER_STATE_DIR` and the configuration override SHALL be absolute and free of colon, CR and LF, checked before any engine operation. In isolated mode, configuration children and the CA mount parent SHALL stay private within the home; escaping symlinks SHALL fail. Documentation SHALL distinguish state isolation from workspace or socket access.

#### Scenario: Top-level state alias
- **WHEN** the selected state path is a symlink to an accessible private directory
- **THEN** its resolved physical path is used as the bind source

#### Scenario: Isolated configuration escapes home
- **WHEN** `.claude` or a profile shared directory resolves outside the selected isolated home through a symlink
- **THEN** startup fails with a path-specific isolation error

#### Scenario: Unusable state path
- **WHEN** `HULL_AMBER_STATE_DIR` is relative or contains a colon
- **THEN** startup fails before any engine query

#### Scenario: Shared isolated child
- **WHEN** an existing profile shared directory inside the isolated home is readable by group or others
- **THEN** startup fails naming the directory

### Requirement: Private state creation preserves the host process umask
Private state-directory creation SHALL NOT change the umask inherited by subsequent host image, launch, or lifecycle commands. Missing state directories SHALL still be created with user-only permissions in shared and isolated modes. Existing ownership, access, mode, and resolved-path checks SHALL remain enforced without recursive permission repair. Documentation SHALL distinguish this host creation policy from actual container process and file modes.

#### Scenario: Caller umask is preserved for later host commands
- **WHEN** the wrapper starts under caller umask `0022` or `0002` and creates missing state directories
- **THEN** subsequent host Podman commands inherit the caller's original umask
- **AND** the created state directories deny group and other access

#### Scenario: Private creation applies in both state modes
- **WHEN** shared Claude configuration, toolchain state, or an isolated application home and its configuration directories must be created
- **THEN** each directory created by those state operations has user-only permissions
- **AND** existing private-directory validation and isolated symlink-escape rejection still apply

#### Scenario: Unsafe existing directories are not repaired
- **WHEN** a selected credential directory already grants group or other access
- **THEN** startup fails with the existing path-specific privacy error
- **AND** existing permissions are not changed recursively

#### Scenario: Runtime permissions have separate evidence
- **WHEN** validation reports the modes of files created by a container session
- **THEN** it records actual container umask and observed file and directory modes
- **AND** it does not infer those modes from the host's private state-creation umask

### Requirement: Compatible shared state by default
With `HULL_AMBER_STATE_DIR` unset or empty, the wrapper SHALL mount `${CLAUDE_CONFIG_DIR:-$HOME/.claude}` (or `<host_root>/<wrapper>/config` when a host sandbox data directory is active and no override is set) read/write at `/hull-home/.claude`, below an ephemeral tmpfs home. Other home content, except toolchain state, SHALL disappear with the session, and the wrapper SHALL NOT create unused host cache or share directories.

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
- **THEN** the write succeeds and the file is absent in the next session
