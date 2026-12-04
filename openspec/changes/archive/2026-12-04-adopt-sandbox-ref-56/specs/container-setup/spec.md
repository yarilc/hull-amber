## ADDED Requirements

### Requirement: Portable host wrapper preferences for machine recovery
When a host sandbox data directory is active, setup SHALL save versioned non-secret portable preferences (`schema_version: 1`: `wrapper`, `network`, `auth`, `state_mode`, `yolo`, `worktree`, budgets, `run_timeout`, `trust_ca`) atomically to `<host_root>/<wrapper>/preferences.json` upon activation. On a fresh machine with no guest `setup.json`, setup SHALL validate and load `preferences.json` to seed defaults without auto-migrating guest credentials.

#### Scenario: Portable preferences saved on activation
- **WHEN** setup activates a release with a host sandbox data directory active
- **THEN** setup writes `<host_root>/<wrapper>/preferences.json` atomically with `schema_version: 1`, matching `wrapper`, and only non-secret portable settings (omitting guest-local paths, image IDs, and credentials)

#### Scenario: Fresh Podman Machine seeds defaults from host preferences
- **WHEN** the Podman Machine was recreated so no guest `setup.json` exists, `<host_root>/<wrapper>/preferences.json` exists, and the operator runs `--container-setup` or `--container-advanced-setup`
- **THEN** setup validates `preferences.json`, seeds the questionnaire defaults (including `state_mode` mapping to `<host_root>/<wrapper>/config` or `<host_root>/<wrapper>/state`, `worktree`, `auth`, and saved budgets/lifetime in advanced setup), and neither copies nor imports guest-local credentials

#### Scenario: Malformed or untrusted host preferences refused
- **WHEN** `<host_root>/<wrapper>/preferences.json` is a symlink, has an unsupported schema version, contains unknown fields, mismatches the wrapper name, or fails privacy validation
- **THEN** setup fails naming `preferences.json` before mutating installation state or preparing images

### Requirement: Post-setup saved toolchain restore prompt
After setup activates a release and finishes re-verification while a host sandbox data directory is active, if `<host_root>/shared/toolchains/` holds saved recipes not installed in the guest library, setup SHALL list them and offer interactively to restore them. Declining or encountering a restore failure SHALL NOT fail or roll back the activated release.

#### Scenario: Operator accepts post-setup toolchain restore
- **WHEN** setup activates a release on a fresh machine while `<host_root>/shared/toolchains/` contains saved recipes absent from the guest library and the operator answers yes
- **THEN** setup invokes `--container-toolchain restore` using the activated release so missing toolchains are installed in dependency order and verified against the new runtime image

#### Scenario: Operator declines post-setup toolchain restore
- **WHEN** saved host toolchain recipes are missing from the guest library and the operator declines the post-setup restore prompt
- **THEN** setup completes normally, keeps the activated release ready, and prints the `<command> --container-toolchain restore` command for later use

#### Scenario: Restore failure does not roll back the activated sandbox
- **WHEN** the operator accepts the post-setup restore prompt and one or more saved recipes fail to restore (for example due to a missing local archive or offline failure)
- **THEN** setup reports the restore failure and retry command, keeps the activated release ready, and does not roll back the sandbox installation

#### Scenario: No prompt when all saved toolchains are already installed
- **WHEN** no host recipe directory exists or every saved recipe under `<host_root>/shared/toolchains/` is already present in the guest library
- **THEN** setup displays no toolchain restore prompt

## MODIFIED Requirements

### Requirement: Workflow questionnaire with explicit defaults
Basic setup SHALL select Claude's `provider` mode. For choices omitted from the basic questionnaire, it SHALL resolve the defaults the advanced questionnaire would offer, including compatible saved settings (and host `preferences.json` on a fresh Podman Machine), subject to the basic overrides for networking, resources, CA trust and YOLO. When a host sandbox data directory is active, default shared configuration SHALL be `<host_root>/<wrapper>/config` and default isolated state SHALL be `<host_root>/<wrapper>/state`. Advanced setup SHALL offer the existing conditional choices and saved answers.

#### Scenario: First basic setup
- **WHEN** a profile is installed for the first time through basic setup
- **THEN** setup selects `provider` with account authentication
- **AND** it uses shared state (`<host_root>/<wrapper>/config` when a host sandbox data directory is active, or `~/.claude` on native Linux), the current workspace and the default installation, command and runtime paths

#### Scenario: Basic rerun over advanced preferences
- **WHEN** basic setup reruns over an installation with a saved mode different from the basic selection
- **THEN** basic setup selects `provider`
- **AND** it retains applicable defaults for the other omitted settings, including a supported saved provider method

#### Scenario: First setup choices
- **WHEN** advanced setup runs with a reachable or startable same-host service
- **THEN** it offers `offline`, `mirror`, `provider` and `unrestricted`
- **AND** it defaults to `provider` with account authentication on a fresh install and offers saved choices on rerun
- **AND** it explains and collects the existing network, authentication, state, scope, paths, CA trust and authority choices where applicable

#### Scenario: Provider selected
- **WHEN** advanced setup selects Claude's provider mode
- **THEN** it offers account and API authentication, selects the corresponding `anthropic-account` or `anthropic-api` policy profile, and requires no API key during setup

#### Scenario: Previously saved network mode
- **WHEN** advanced setup reruns with saved preferences and a reachable or startable service
- **THEN** its network question proposes the saved mode, including explicit offline

### Requirement: Installed host prerequisites only
Setup SHALL check that Podman is installed and the chosen engine supports Linux rootless operation. It SHALL diagnose missing user-session, rootless, native-storage and selected-mode dependencies with actionable guidance. It SHALL NOT install host packages, invoke privilege escalation, edit subordinate ID ranges, enable lingering or modify system-wide WSL configuration. On macOS and Windows, the host entry MAY initialize and configure the user-scoped dedicated Podman Machine through the installed `podman` CLI without privilege escalation or modifying `.wslconfig` or `~/.config/containers/containers.conf`.

#### Scenario: Podman missing or rootless unavailable
- **WHEN** Podman is absent or the engine cannot operate rootlessly
- **THEN** setup stops before image operations and reports the prerequisite and next action
- **AND** no package manager, sudo command or rootful fallback runs

#### Scenario: Unsupported restricted platform
- **WHEN** the selected restricted mode fails the existing platform or enforcement prerequisites
- **THEN** setup reports that mode as unavailable and does not publish a ready configuration or select unrestricted mode automatically

#### Scenario: Dedicated Podman Machine preparation stays user-scoped
- **WHEN** macOS or Windows setup initializes or configures the dedicated `sandboxes` Podman Machine
- **THEN** it uses only the installed user-scoped `podman` CLI and writes shared machine settings under the user's `~/.config/sandboxes/machine.json`
- **AND** it does not install packages, escalate privileges, edit `~/.config/containers/containers.conf`, or edit `%USERPROFILE%\.wslconfig`

### Requirement: Protected complete installation
Setup SHALL prepare all files needed for the selected workflow in a native installation outside writable workspace, worktree-parent and state trees, including the shared launcher core and the agent launcher part. It SHALL validate ownership, ancestor permissions and overlaps, create missing private directories, and refuse unsafe existing paths without recursive permission repair, credential imports, relabeling or added privileges. When a host sandbox data directory is active, setup SHALL allow the wrapper's own state mounts inside `<host_root>/<wrapper>/` and `<host_root>/shared/<shared_dir>` while keeping workspaces outside `<host_root>` and isolating state mounts from `machine.json`, `preferences.json`, `shared/mirrors/`, `shared/toolchains/`, and sibling wrapper directories.

Managed launches SHALL verify the entry script, the launcher core and the agent launcher part as protected files. Setup and its smoke checks SHALL ignore host values of `CLAUDE_CONTAINER_ENV_VARS` and `CLAUDE_CONTAINER_READONLY_STATE`.

#### Scenario: Checkout on a Windows mount
- **WHEN** setup runs from a checkout on a permission-emulating Windows filesystem and the user selects a valid native installation
- **THEN** it copies the required installation inputs to native storage and validates them there
- **AND** it does not require executing a compiled guard on the source mount

#### Scenario: Unsafe installation or state path
- **WHEN** a chosen path has unsafe ancestors, cannot enforce private permissions (and is not under a Windows host-NTFS-ACL-verified sandbox root on `drvfs`), or overlaps an application-writable mount
- **THEN** setup identifies the path and fails without modifying existing permissions or claiming completion

#### Scenario: Host sandbox control and sibling paths stay isolated from state mounts
- **WHEN** setup or a managed launch with `<host_root>` active selects a state directory that equals `<host_root>`, `<host_root>/<wrapper>`, or `<host_root>/shared`, or overlaps `machine.json`, `preferences.json`, `shared/mirrors/`, `shared/toolchains/`, or another wrapper's subtree
- **THEN** validation fails before image preparation or container launch naming the conflicting path

#### Scenario: Installed launcher core
- **WHEN** setup completes an installation
- **THEN** the release contains `launcher/core.sh` and `agent/launcher.sh` as protected files, and a managed launch refuses a release where either is writable by others

### Requirement: Saved budgets govern managed launches and verification
The managed launcher SHALL supply the saved budgets and lifetime through `CLAUDE_CONTAINER_MEMORY_LIMIT`, `CLAUDE_CONTAINER_CPU_LIMIT`, `CLAUDE_CONTAINER_PIDS_LIMIT` and `CLAUDE_CONTAINER_RUN_TIMEOUT` when these are absent from the launch environment. An explicitly present variable SHALL take precedence. Setup smoke and qualification SHALL use the saved values for every budget the engine can enforce, through its cgroup controller or the process rlimit fallback.

#### Scenario: Managed launch uses saved budgets
- **WHEN** the user launches through the managed command with no budget variables exported
- **THEN** the agent container receives the saved budgets and lifetime
- **AND** a restricted launch reuses the setup report when it matches the current identity and is reusable, or qualifies the same settings for the current host

#### Scenario: Explicit override differs from qualified values
- **WHEN** the user exports `CLAUDE_CONTAINER_MEMORY_LIMIT=16g` for a restricted managed launch qualified with `4g`
- **THEN** the managed bootstrap qualifies the effective 16g limit and starts the application only after qualification succeeds

#### Scenario: Smoke verifies saved values
- **WHEN** setup runs its installed smoke check
- **THEN** the smoke compares the effective cgroup limits of every cgroup-enforced budget with the saved budgets, not with ambient environment values
- **AND** when the process budget uses the rlimit fallback, it compares the effective soft and hard process rlimit with the saved process budget
- **AND** it requires every budget whose controller is missing to have no cgroup limit

#### Scenario: Setup plan names unenforced budgets
- **WHEN** setup runs on an engine that does not delegate the `cpu` controller
- **THEN** the setup plan lists the CPU budget as not enforced, with the missing controller, and setup continues without an extra question

#### Scenario: Setup plan names the process rlimit fallback
- **WHEN** setup runs on an engine that does not delegate the `pids` controller, on a host that counts the process rlimit per container
- **THEN** the setup plan lists the process budget as enforced through the process rlimit, with the missing controller, and setup continues without an extra question

#### Scenario: Setup plan names a cgroup manager without limits
- **WHEN** setup runs on a rootless engine with the `cgroupfs` cgroup manager that reports every controller
- **THEN** the setup plan lists no enforced cgroup budget, names the `cgroupfs` manager as the reason for the memory and CPU budgets, and lists the process budget mechanism
- **AND** setup continues without an extra question

### Requirement: Basic setup questions and defaults
Basic setup SHALL ask for the agent memory, CPU and process limits with respective defaults `4g`, `2` and `512`, then ask whether to trust a host CA bundle with default `no`. When trust is enabled, it SHALL ask for a bundle file with default `/etc/ssl/certs/ca-certificates.crt`. These defaults apply on first setup and reruns. When invoked by the macOS or Windows entry with a host-captured CA trust selection from dedicated machine pre-setup, basic setup SHALL apply that selection without asking for host CA trust a second time, resolving the guest's imported system bundle automatically when enabled while still validating that the file is readable before image preparation.

#### Scenario: Effective default answers
- **WHEN** the user accepts the basic questionnaire defaults
- **THEN** setup records the three specified resource limits and leaves host CA trust disabled
- **AND** it does not ask for a bundle path

#### Scenario: CA opt-in inside a Podman Machine
- **WHEN** the user enables host CA trust during macOS or Windows dedicated machine pre-setup
- **THEN** guest basic setup applies host CA trust without prompting for CA trust again and selects the machine's imported system CA bundle automatically
- **AND** guest advanced setup proposes that imported system CA bundle as the default while still allowing a custom guest-readable bundle path
- **AND** setup requires a readable regular file before preparing images under the selected trust settings

#### Scenario: Basic setup skips advanced questions
- **WHEN** the user runs basic setup with a usable service
- **THEN** the only guest questions are the basic questionnaire (excluding the already-answered host CA question when provided by macOS or Windows pre-setup) and any outstanding acknowledgement for the selected network mode
- **AND** authentication uses the existing credentials or prints pending instructions without asking to log in
