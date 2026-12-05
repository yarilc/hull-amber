# Spec Delta

## MODIFIED Requirements

### Requirement: Read-only system and caller identity
Sessions SHALL use a read-only container root, `--userns=keep-id`, and the caller's UID/GID. Writable persistent binds SHALL be limited to the selected workspace and state mode. No Podman socket SHALL be mounted into a session. The host CA exception SHALL remain a read-only single-file mount governed by `host-ca-trust`.

#### Scenario: Ordinary session boundaries
- **WHEN** a session writes to its workspace and attempts to change `/usr`
- **THEN** workspace files belong to the caller and the system write fails
- **AND** a host sentinel outside all selected mounts is inaccessible, also through containers started by the session's container engine

#### Scenario: Worktree expansion
- **WHEN** `--hull-git-worktree` selects the immediate physical parent
- **THEN** the entire selected parent is writable as specified by `workspace-mounts`, with no additional inferred Git mounts

### Requirement: Agent containers have explicit resource budgets
Every agent container SHALL be created with a memory limit, a CPU limit and a process limit for each budget whose cgroup v2 controller (`memory`, `cpu`, `pids`) the verified rootless engine delegates. The defaults are 6 GiB memory, 4 CPUs and 1024 processes. `HULL_AMBER_MEMORY_LIMIT`, `HULL_AMBER_CPU_LIMIT` and `HULL_AMBER_PIDS_LIMIT` SHALL override them. No value SHALL disable a budget; only a missing controller leaves it unenforced.

#### Scenario: Default budgets
- **WHEN** a session starts with none of the budget variables set on an engine delegating the `cpu`, `memory` and `pids` controllers
- **THEN** the container is created with 6 GiB memory, 4 CPUs and 1024 processes

#### Scenario: Operator overrides budgets
- **WHEN** the operator sets `HULL_AMBER_MEMORY_LIMIT=8g`, `HULL_AMBER_CPU_LIMIT=1.5` and `HULL_AMBER_PIDS_LIMIT=1024` on an engine delegating all three controllers
- **THEN** the container is created with exactly those limits

#### Scenario: Invalid or unbounded budget value
- **WHEN** a budget variable is empty-but-set with whitespace, zero, negative, `-1`, `max`, non-numeric, or has an unsupported unit
- **THEN** the wrapper exits with status 1 and names the variable before any engine query, state creation or image operation

#### Scenario: Controller not delegated
- **WHEN** the verified engine does not delegate the `cpu` controller
- **THEN** the container is created without a CPU limit, while the memory and process limits are still applied when their controllers are delegated
- **AND** the session continues and prints a notice naming the unenforced CPU budget and why it is unenforced

### Requirement: Independent approvals
`HULL_AMBER_YOLO` SHALL control only the `--dangerously-skip-permissions` argument that Claude's approval-bypass hook adds in Claude mode. It SHALL accept the shared boolean forms case-insensitively and reject invalid values before image operations. Shell mode SHALL NOT receive the flag.

Shell, YOLO and native permission settings SHALL NOT weaken the outer network boundary, and a session container engine SHALL NOT widen it.

#### Scenario: Four combinations in either state mode
- **WHEN** unrestricted runtime mode is selected with YOLO enabled and disabled, in shared and isolated modes
- **THEN** only YOLO determines flag injection, and no session receives a Podman socket or a delegation variable
- **AND** a leftover exact Podman opt-in stops startup with migration guidance in both modes

#### Scenario: Native permissions explicitly supplied
- **WHEN** YOLO is disabled but a native permission flag is passed directly to Claude
- **THEN** the wrapper forwards that argument without claiming to enforce native approvals
- **AND** disabled YOLO overrides neither native CLI arguments nor saved permission settings

#### Scenario: Approvals cannot change egress
- **WHEN** an offline or provider session uses shell mode, YOLO, or a native permission-bypass setting
- **THEN** its selected network restriction still applies
- **AND** a leftover exact `HULL_AMBER_PODMAN=1` stops startup in either state mode, and containers started by the session's engine get no network path that the session lacks

### Requirement: Launch inputs on SELinux hosts
Every restricted launch SHALL mount staged, verified copies of the release files it binds, with a private container label. Every launch or image build with host CA trust enabled SHALL mount or pass a private `0400` staged copy of the selected host CA bundle from the labeled session directory or a labeled temporary build stage. On SELinux engines, a launch SHALL label only copies and directories it creates, including its new session directory before anything is created in it, and SHALL stop before container creation when an existing wrapper-owned directory it mounts has no container-accessible label.

#### Scenario: Guard from a release that containers cannot map
- **WHEN** SELinux is enforcing and the release lives where confined containers cannot map or read its files
- **THEN** the session runs a staged copy of the guard whose digest matches the verified guard, with staged copies of the resolver configuration and, in mirror and provider modes, of the relay modules
- **AND** the release files keep their labels and the copies are removed with the session

#### Scenario: Existing directory without a container label
- **WHEN** SELinux is enabled and an existing state directory or toolchain library that the launch mounts has neither the shared container label nor a fixed filesystem context
- **THEN** the launch stops before creating the container, names the directory and directs the operator to rerun setup or to label that directory
- **AND** the launch does not relabel the directory

#### Scenario: Directory created by the launch
- **WHEN** SELinux is enabled and the launch creates a new state directory or toolchain library
- **THEN** it gives that new empty directory the shared container label before mounting it

#### Scenario: Session directory on an SELinux engine
- **WHEN** SELinux is enforcing and a launch creates its private session directory, in the egress runtime directory or the temporary directory
- **THEN** the new empty directory gets the shared container label before any session file is created in it
- **AND** the egress proxy can read its configuration and write its transport and logs, and the agent and the session container engine can read the session files mounted into them
- **AND** a failure to label it stops the launch before any container is created

#### Scenario: Host CA bundle on an SELinux engine
- **WHEN** SELinux is enforcing and a launch runs with host CA trust enabled for a custom bundle file in the operator's home directory
- **THEN** the launch writes a private `0400` copy of the bundle into the labeled session directory and mounts that copy read-only into the agent container (and into the session container engine when active)
- **AND** confined containers read the staged bundle without relabeling the operator's original file, and the staged copy is removed at shutdown

#### Scenario: Image build with host CA bundle on an SELinux engine
- **WHEN** SELinux is enforcing and `--hull-build`, an on-demand build, or setup's guard-toolchain build runs with host CA trust enabled
- **THEN** the build creates a private temporary stage directory, gives the empty directory the shared container label before writing the `0400` bundle copy, passes the staged copy as `id=build-ca`, and removes the stage directory afterwards
- **AND** a failure to label the stage directory stops the build before invoking `podman build` and removes the stage directory

#### Scenario: Engine without SELinux
- **WHEN** the verified engine reports SELinux disabled
- **THEN** no label check or labeling takes place, and launches still mount staged release copies and staged host CA copies

#### Scenario: Operator workspace
- **WHEN** the operator's workspace has a label that confined containers cannot use
- **THEN** the launch neither labels nor checks it, and the engine reports any denial
