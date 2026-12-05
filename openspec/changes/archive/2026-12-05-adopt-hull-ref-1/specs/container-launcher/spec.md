# Spec Delta

## MODIFIED Requirements

### Requirement: Supported launch contexts
The wrapper SHALL support local Podman and an explicit same-host absolute Unix `CONTAINER_HOST` with a socket pathname beyond `/`. It SHALL reject named connections, TCP/SSH endpoints, implicit remote contexts, and pathless Unix endpoints; malformed explicit endpoints SHALL fail before any engine query. Documentation SHALL require bind sources and build paths to exist at their original absolute host paths.

#### Scenario: Explicit same-host Unix service
- **WHEN** the wrapper runs inside a container using an explicit Unix service endpoint on the same host
- **THEN** it supports launch after engine verification and preserves absolute bind paths

#### Scenario: Unsupported context
- **WHEN** `CONTAINER_CONNECTION` is nonempty, `CONTAINER_HOST` uses TCP/SSH, or the engine reports remote operation without an explicit Unix endpoint
- **THEN** startup fails before image operations with supported-context guidance

#### Scenario: Unix endpoint lacks a socket pathname
- **WHEN** `CONTAINER_HOST` is `unix://`, `unix:///`, or names only slash characters after the scheme
- **THEN** startup fails with an absolute socket-path diagnostic before querying Podman or performing image operations
- **AND** the rejection applies whether or not the session would get a container engine

#### Scenario: Relative Unix endpoint
- **WHEN** `CONTAINER_HOST` is a Unix endpoint with a relative path
- **THEN** startup fails before querying Podman with guidance to use an absolute socket pathname

#### Scenario: Help ignores invalid launch configuration
- **WHEN** `--hull-help` is requested with a pathless Unix endpoint
- **THEN** help succeeds without contacting an engine or creating state

### Requirement: Transparent invocation and terminal handling
The wrapper SHALL preserve the order, spaces, and empty values of forwarded Claude arguments. It SHALL preserve stdin and allocate a TTY only when stdin and stdout are terminals. Shell mode SHALL start Bash with the selected mounts and identity and pass the wrapper's arguments to Bash in every network mode, without the permission-bypass flag.

The session environment SHALL be as follows:
- The session SHALL receive `USER`, `EDITOR=nano` and `VISUAL=nano`, plus `TERM`, `COLORTERM`, `LANG` and `LC_ALL` by name when set.
- Unrestricted sessions SHALL also receive `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY`, `NO_PROXY` and their lowercase forms by name when set. Restricted sessions SHALL never receive them.
- Offline and unrestricted sessions SHALL forward no credential variable, unless `HULL_AMBER_ENV_VARS` lists it in unrestricted mode.

Restricted-mode Claude and shell invocations SHALL enter through the protected Landlock/seccomp bootstrap before untrusted initialization. Arguments, stdin, terminal allocation, signals, and application status SHALL retain the same contract.

#### Scenario: Pipeline invocation
- **WHEN** Claude is invoked with redirected stdin and arguments containing spaces or empty values
- **THEN** stdin and arguments reach Claude unchanged without mandatory TTY allocation

#### Scenario: Interactive session
- **WHEN** stdin and stdout are terminals
- **THEN** the wrapper allocates a TTY and forwards an existing `TERM` by name

#### Scenario: Shell invocation
- **WHEN** `--hull-shell -c 'echo ok'` is used with enabled YOLO, in any network mode
- **THEN** Bash receives `-c 'echo ok'` and not the permission-bypass flag

#### Scenario: Bootstrap rejects preparation
- **WHEN** restricted-mode bootstrap validation or confinement fails
- **THEN** it exits nonzero without executing the application or an agent-controlled initialization hook
- **AND** the wrapper preserves that failure, reports the enforcement stage on stderr, and removes owned setup resources

#### Scenario: Target WSL enforcement
- **WHEN** the session runs on the measured WSL x86_64 target or a locally qualified native Linux/WSL2 x86_64 installation with usable Landlock ABI >= 3 and standard OCI policy
- **THEN** bootstrap preparation supports that ABI without requiring a kernel upgrade or ABI-9 features
- **AND** both required enforcement layers must install before application initialization

#### Scenario: Guarded pipeline and terminal
- **WHEN** a supported restricted session receives piped input or an interactive terminal
- **THEN** the bootstrap and relay preserve empty/spaced arguments and input/terminal behavior
- **AND** bootstrap diagnostics do not contaminate application stdout

#### Scenario: Locale and proxy forwarding
- **WHEN** the host sets `LANG`, `HTTPS_PROXY` and `EDITOR=vim`
- **THEN** an unrestricted session receives `LANG` and `HTTPS_PROXY` by name and `EDITOR=nano`
- **AND** an offline session receives `LANG` but not `HTTPS_PROXY`

### Requirement: Side effect free wrapper help
`--hull-help` SHALL display wrapper options and environment controls successfully without requiring Podman, creating state, or performing engine or image operations.

#### Scenario: Help without prerequisites
- **WHEN** wrapper help is requested with Podman unavailable and invalid runtime configuration
- **THEN** help succeeds without creating directories or contacting an engine

### Requirement: Predictable image operations
The wrapper SHALL build an absent image, and refresh it on `--hull-build`, only with explicit `HULL_AMBER_MAINTENANCE=1`. It SHALL use the Containerfile beside the resolved wrapper script. Without that exact authorization, a required build SHALL fail with maintenance guidance before image acquisition or build. Runtime network mode SHALL NOT grant maintenance authority or imply filtering of host image pulls or build RUN steps. An image-inspection error other than absence SHALL fail without starting a build or container. Build failures SHALL stop the launch and preserve the failure status.

A build SHALL proceed as follows:
- It SHALL first pull any missing exact `FROM` base.
- It SHALL then run `podman build --pull=never --format docker` without a timeout and with stdin from `/dev/null`.
- It SHALL pass a trusted host CA bundle only as the `build-ca` build secret.

Every image SHALL carry a `build-inputs-hash` label over its build inputs. A launch SHALL refuse an image whose label does not match the current inputs, with rebuild guidance.

`--hull-build` with no Claude argument SHALL validate every launch setting, build, and exit without a session. `--hull-git-worktree` and `--hull-shell` do not count as Claude arguments.

An image name with whitespace or control characters SHALL be refused before any engine operation.

#### Scenario: Image absent from an external workspace
- **WHEN** the wrapper is invoked through a symlink outside its repository with explicit unrestricted mode, the image is absent, and maintenance is explicitly authorized
- **THEN** it builds using the Containerfile beside the physical wrapper script

#### Scenario: Inspection failure
- **WHEN** image inspection reports an engine error rather than absence
- **THEN** the wrapper exits nonzero without attempting a build or launch

#### Scenario: Explicit build fails
- **WHEN** `--hull-build` is requested with explicit maintenance authorization and the build fails
- **THEN** the wrapper returns the build failure status without creating a session container

#### Scenario: Build requires separate authorization
- **WHEN** an image is absent or `--hull-build` is requested without exact maintenance authorization
- **THEN** the wrapper exits before any pull or build with guidance for an operator maintenance invocation
- **AND** neither provider nor unrestricted runtime mode implicitly authorizes that build

#### Scenario: Restricted setup gates build
- **WHEN** a restricted session, including the default provider mode, lacks a protected installation or its provider settings, selects an invalid policy, or carries a leftover exact `HULL_AMBER_PODMAN=1`
- **THEN** startup fails before image build even with maintenance authorization

#### Scenario: Build-only operation
- **WHEN** `--hull-build` is given with maintenance authorization and no Claude argument, also together with `--hull-git-worktree`
- **THEN** the wrapper validates its settings, builds the image and exits with the build status without creating a container
- **AND** an invalid setting, such as a leftover delegation opt-in, stops it before the build

#### Scenario: Stale image
- **WHEN** the Containerfile or another build input changed after the image was built
- **THEN** a launch without `--hull-build` stops before creation and names the rebuild command

### Requirement: Minimal image build context
Automatic and explicit image builds SHALL exclude repository metadata, local credentials and state, caches, and unrelated project files from the build context. The build recipe and explicitly required build inputs SHALL remain available. This filtering SHALL apply when the wrapper is invoked through a symlink or outside its repository.

#### Scenario: Sensitive and unrelated files are excluded
- **GIVEN** a synthetic build context contains Git metadata, Claude configuration, isolated state, environment files, caches, and an unrelated nested file
- **WHEN** the repository's build-context filtering is applied
- **THEN** those files are unavailable to build instructions consuming the context
- **AND** the Containerfile remains available

#### Scenario: Both wrapper build paths use the filter
- **WHEN** an absent image triggers an automatic build or `--hull-build` requests a refresh from another working directory
- **THEN** both builds use the filtered context beside the resolved wrapper script
- **AND** build failures retain their existing status and prevent launch

### Requirement: Restricted launches require current local qualification
Before `offline`, `mirror` or `provider` application execution, the wrapper SHALL validate a protected successful report matching the effective launch inputs and current Linux boot. A protected managed launch SHALL run the fixed qualification gate if matching evidence is absent. Outside managed bootstrap, absent evidence SHALL require setup or explicit qualification as applicable. Per-launch enforcement checks remain mandatory.

#### Scenario: Changed environment or artifacts
- **WHEN** a managed restricted launch has a different eligible boot, engine, code, image, mode, policy or hardening identity
- **THEN** the bootstrap runs the credential-free gate using the effective identity and starts the application only after it succeeds
- **AND** the current report identifies what actually passed

#### Scenario: No matching report for a direct manual launch
- **WHEN** an operator starts a manually prepared restricted installation with no current report outside the managed bootstrap
- **THEN** startup stops with qualification guidance before application execution

#### Scenario: Missing prerequisites or unsafe evidence
- **WHEN** required prepared assets are missing or ineligible, the qualification report path is unsafe, or an existing report for the current identity is invalid
- **THEN** startup fails before application execution with a diagnostic and no unrestricted fallback
- **AND** bootstrap does not repair permissions or replace unsafe evidence

#### Scenario: Gate fails during bootstrap
- **WHEN** a managed restricted launch cannot complete all mandatory gate checks for its effective identity
- **THEN** startup reports the failed qualification, cleans up owned gate resources, and never starts the application

#### Scenario: No restricted session is requested
- **WHEN** the operator invokes help, a host management command that starts no session, or an unrestricted session
- **THEN** startup does not run restricted qualification

#### Scenario: Concurrent launches require the same evidence
- **WHEN** two managed launches need new reusable evidence for the same identity in the same release
- **THEN** one runs the gate at a time and the other checks for its successful report before running a gate of its own

#### Scenario: Matching evidence
- **WHEN** a trusted complete report matches the effective restricted workflow and all per-launch enforcement checks pass
- **THEN** the requested application can start with its existing argument, stdin, terminal and exit-status semantics
- **AND** a locally qualified combination without recorded full acceptance is visibly identified as not release-measured

#### Scenario: Explicit qualification operation
- **WHEN** the operator invokes the dedicated qualification operation without a current report
- **THEN** only the protected gate fixtures run through normal confinement and resource preparation
- **AND** no supplied application command or writable fixture can execute through the report-check exception

#### Scenario: Default mode reaches the qualification check
- **WHEN** a launch leaves `HULL_AMBER_NETWORK` unset
- **THEN** the qualification check and every Python helper use `provider`, the mode the launcher resolved from the profile

#### Scenario: Explicit mirror mode requires qualification
- **WHEN** `HULL_AMBER_NETWORK=mirror` is selected for a qualified installation
- **THEN** the session reports `network mode=mirror` and reaches approved dependency profiles through the confined mirror
- **AND** the launch uses the restricted guard and no provider policy or authentication method

### Requirement: Actionable missing-setup admission
An unset or empty effective `HULL_AMBER_NETWORK` SHALL select `provider`, Claude's default. Without a built guard or any of the four provider settings (`NETWORK_PROFILE`, `NETWORK_POLICY`, `NETWORK_RUNTIME_DIR`, `EGRESS_IMAGE`), it SHALL exit 1 with setup guidance before engine queries or state creation. Explicit `mirror` mode SHALL require a protected installation, runtime directory, and egress image without provider policy. Invalid modes SHALL fail naming `offline, mirror, provider, or unrestricted`.

#### Scenario: First ordinary invocation
- **WHEN** the wrapper is invoked without an effective network mode and without provider settings, interactively or with redirected input
- **THEN** it returns status 1 with the setup-required stderr message and no application stdout
- **AND** it creates no state or runtime resources and performs no engine or image operation

#### Scenario: Build and shell options cannot supply configuration
- **WHEN** an unconfigured ordinary invocation uses shell, build or worktree options, including combinations with `HULL_AMBER_MAINTENANCE=1`
- **THEN** it receives the same setup-required refusal before state creation or engine operations
- **AND** maintenance consent does not select a runtime mode

#### Scenario: Other environment settings do not imply setup
- **WHEN** an ordinary invocation without a nonempty network mode supplies state, image, endpoint or authority settings, or only some of the four provider settings
- **THEN** it receives setup guidance before runtime validation of those settings
- **AND** configuration or report files present in the current directory do not admit the launch

#### Scenario: Default provider launch with saved settings
- **WHEN** the network mode is unset and the four provider settings are present
- **THEN** the wrapper runs a provider session with every provider, protected-installation and qualification check

#### Scenario: Dedicated entry points remain reachable
- **WHEN** help, interactive setup, `--hull-mirror`, or standalone qualification is requested without a network mode
- **THEN** that entry point keeps its own argument, terminal, prerequisite and enforcement checks without ordinary missing-setup admission
- **AND** help still takes precedence and qualification still cannot execute a supplied application command

#### Scenario: Invalid network mode rejected
- **WHEN** `HULL_AMBER_NETWORK` is set to an unrecognized nonempty value
- **THEN** the wrapper exits with status 1 before any engine query or state creation and names `offline, mirror, provider, or unrestricted`

### Requirement: Optional session lifetime limit
`HULL_AMBER_RUN_TIMEOUT` SHALL set the native engine lifetime of the agent container in whole seconds. When it is unset, empty or `0`, no lifetime limit SHALL apply. Any other value that is not a positive decimal integer SHALL fail with status 1 before engine queries. The limit SHALL be independent of the 20-second shutdown budget and of proxy lifetime.

#### Scenario: Lifetime disabled by default
- **WHEN** `HULL_AMBER_RUN_TIMEOUT` is unset
- **THEN** the agent container is created without a lifetime limit

#### Scenario: Lifetime expires
- **WHEN** `HULL_AMBER_RUN_TIMEOUT=60` is set and the application is still running after 60 seconds
- **THEN** the engine stops the agent container
- **AND** the wrapper prints a stderr notice that the session lifetime limit was reached
- **AND** the wrapper exits with the engine client's status (255 on the measured Podman 4.9.3 server), then cleans up owned resources, including a provider proxy, within the shutdown budget

#### Scenario: Session ends before the limit
- **WHEN** the application exits before the limit
- **THEN** the wrapper propagates the application exit status unchanged and prints no lifetime notice

#### Scenario: Invalid lifetime value
- **WHEN** `HULL_AMBER_RUN_TIMEOUT` is negative, fractional or non-numeric
- **THEN** the wrapper exits with status 1 and names the variable before any engine query or state creation

### Requirement: Qualification binds agent hardening settings
The qualification identity of a restricted installation SHALL include:
- the agent capability and no-new-privileges settings.
- the selected memory, CPU and process budgets.
- the set of agent and proxy budgets actually enforced, as determined by the controllers the engine delegates.
- the mechanism enforcing each agent and proxy process budget: cgroup controller, process rlimit, or none.
- the session lifetime setting.

Different effective settings SHALL require new qualification evidence before application execution.

#### Scenario: Budget changed after qualification
- **WHEN** a restricted installation was qualified with default budgets and the operator launches with `HULL_AMBER_PIDS_LIMIT=1024`
- **THEN** the managed bootstrap qualifies the effective 1024-process budget before the application starts

#### Scenario: Qualification with matching settings
- **WHEN** the operator qualifies and launches with the same budgets and lifetime
- **THEN** the qualification check accepts the report

#### Scenario: Controller delegation changed after qualification
- **WHEN** an installation was qualified while `cpu` was not delegated and the engine later delegates `cpu`
- **THEN** the previous report does not qualify the new enforcement configuration and startup requires a new successful gate

#### Scenario: Process budget mechanism changed after qualification
- **WHEN** an installation was qualified with the agent process budget on the process rlimit fallback and the engine later delegates `pids`
- **THEN** the previous report does not qualify the new enforcement configuration and startup requires a new successful gate

### Requirement: Hardening controls are documented
Wrapper help and `docs/security.md` (linked from `README.md`) SHALL document:
- the budget variables, their defaults and accepted formats;
- the process rlimit fallback, its per-session scope, the condition under which it applies, and that memory and CPU have no fallback;
- the lifetime variable;
- the unsafe-workspace override and the refused directories;
- that capabilities are dropped in every mode.

Help SHALL remain side effect free.

#### Scenario: Operator reads wrapper help
- **WHEN** the operator runs `--hull-help`
- **THEN** the output lists `HULL_AMBER_MEMORY_LIMIT`, `HULL_AMBER_CPU_LIMIT`, `HULL_AMBER_PIDS_LIMIT`, `HULL_AMBER_RUN_TIMEOUT` and `HULL_AMBER_ALLOW_UNSAFE_WORKSPACE` with their defaults
- **AND** no engine query or state creation occurs

#### Scenario: Operator reads about the process rlimit fallback
- **WHEN** the operator reads `docs/security.md` or wrapper help
- **THEN** it states that, without the `pids` controller, the process budget is enforced through the process rlimit per session when the host counts it per container
- **AND** it states that the usable process count is slightly below the budget because of container startup tasks

### Requirement: Extra variables forwarded by name
`HULL_AMBER_ENV_VARS` SHALL list host variable names, separated by whitespace, to forward into the session by name, never by value. An invalid name SHALL stop the launch before any engine or state operation. Unset or empty variables SHALL NOT be forwarded. Reserved names SHALL be skipped with one notice each.

#### Scenario: Listed variable reaches the session
- **WHEN** `HULL_AMBER_ENV_VARS="GH_TOKEN"` is set and `GH_TOKEN` has a value
- **THEN** the session receives `GH_TOKEN` by name and the value is absent from engine arguments

#### Scenario: Names reserved by mode
- **WHEN** the list names a variable the launcher or agent part sets, a proxy, CA or provider-only setting in a restricted mode, or `ANTHROPIC_API_KEY` in a provider session using the `anthropic-account` profile
- **THEN** that name is skipped with a notice

#### Scenario: Reserved or invalid name
- **WHEN** the list names `HOME`, or names `HTTPS_PROXY` in offline mode
- **THEN** that name is skipped with a notice and the session starts
- **AND** a name such as `1BAD` stops the launch before any engine query

### Requirement: First-user setup guidance
README, wrapper help and setup guidance SHALL identify `--hull-setup` as the first step for new users. They SHALL explain:
- the managed launch;
- that `provider` is the default mode;
- the explicit operator alternative;
- that offline sessions cannot reach the Claude API.

Network documentation SHALL describe the default-mode admission consistently.

#### Scenario: User follows first-run guidance
- **WHEN** a new user reads help or the README
- **THEN** instructions show how to invoke setup and then use its managed launcher
- **AND** explain that an offline session cannot reach the Claude API and no unrestricted fallback is automatic

#### Scenario: Operator invokes the wrapper directly
- **WHEN** an operator reads the guidance for direct invocation
- **THEN** it gives explicit mode examples, including separately authorized maintenance, without implying that mode selection proves restricted readiness

### Requirement: Leftover delegation opt-in is refused
An exact `HULL_AMBER_PODMAN=1` in the launch environment SHALL stop every session launch and build-only operation, in every network mode, before any engine query or image operation. The diagnostic SHALL state that host Podman delegation was removed. It SHALL direct the operator to add needed images as toolchains and to unset the variable. Other values of the variable, and the former socket override, SHALL be ignored.

#### Scenario: Unrestricted launch with the old opt-in
- **WHEN** an operator starts an unrestricted session with `HULL_AMBER_PODMAN=1`
- **THEN** the wrapper exits nonzero before querying an engine, names the variable, and points to image toolchains and `docs/toolchains.md`

#### Scenario: Other values
- **WHEN** `HULL_AMBER_PODMAN` is empty or `0`, or `HULL_AMBER_PODMAN_SOCKET` is set
- **THEN** the launch proceeds as if the variables were unset, and no Podman socket is mounted

#### Scenario: Help and toolchain commands
- **WHEN** `--hull-help` or `--hull-toolchain list` runs with `HULL_AMBER_PODMAN=1`
- **THEN** the command succeeds unchanged
