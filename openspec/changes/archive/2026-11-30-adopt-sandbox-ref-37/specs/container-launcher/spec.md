# Spec Delta

## MODIFIED Requirements

### Requirement: Restricted launches require current local qualification
Before an ordinary `offline`, `mirror`, or `provider` application runs, the wrapper SHALL validate a protected successful qualification report matching the current host, engine, enforcement inputs, and resolved network mode (including Claude's `provider` default). Missing or mismatched evidence SHALL stop startup with requalification guidance. A report SHALL NOT replace per-launch checks. Unrestricted launches and wrapper help SHALL NOT require this report.

#### Scenario: Changed environment or artifacts
- **WHEN** any of these differs from the report: kernel/boot, engine version/backend/endpoint, effective security-policy state, guard/code, runtime/proxy image identity, hardening, gate revision, or the selected mode/profile/policy
- **THEN** ordinary restricted startup fails before application execution and requests requalification
- **AND** changing environment variables or managed defaults never suppresses that failure

#### Scenario: Matching evidence
- **WHEN** a trusted complete report matches the effective restricted workflow and all per-launch enforcement checks pass
- **THEN** the requested application can start with its existing argument, stdin, terminal and exit-status semantics
- **AND** a locally qualified combination without recorded full acceptance is visibly identified as not release-measured

#### Scenario: Explicit qualification operation
- **WHEN** the operator invokes the dedicated qualification operation without a current report
- **THEN** only the protected gate fixtures run through normal confinement and resource preparation
- **AND** no supplied application command or writable fixture can execute through the report-check exception

#### Scenario: Default mode reaches the qualification check
- **WHEN** a launch leaves `CLAUDE_CONTAINER_NETWORK` unset
- **THEN** the qualification check and every Python helper use `provider`, the mode the launcher resolved from the profile

#### Scenario: Explicit mirror mode requires qualification
- **WHEN** `CLAUDE_CONTAINER_NETWORK=mirror` is selected for a qualified installation
- **THEN** the session reports `network mode=mirror` and reaches approved dependency profiles through the confined mirror
- **AND** the launch uses the restricted guard and no provider policy or authentication method

### Requirement: Actionable missing-setup admission
An unset or empty effective `CLAUDE_CONTAINER_NETWORK` SHALL select `provider`, Claude's default. Without a built guard or any of the four provider settings (`NETWORK_PROFILE`, `NETWORK_POLICY`, `NETWORK_RUNTIME_DIR`, `EGRESS_IMAGE`), it SHALL exit 1 with setup guidance before engine queries or state creation. Explicit `mirror` mode SHALL require a protected installation, runtime directory, and egress image without provider policy. Invalid modes SHALL fail naming `offline, mirror, provider, or unrestricted`.

#### Scenario: First ordinary invocation
- **WHEN** the wrapper is invoked without an effective network mode and without provider settings, interactively or with redirected input
- **THEN** it returns status 1 with the setup-required stderr message and no application stdout
- **AND** it creates no state or runtime resources and performs no engine or image operation

#### Scenario: Build and shell options cannot supply configuration
- **WHEN** an unconfigured ordinary invocation uses shell, build or worktree options, including combinations with `CLAUDE_CONTAINER_MAINTENANCE=1`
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
- **WHEN** help, interactive setup, `--container-mirror`, or standalone qualification is requested without a network mode
- **THEN** that entry point keeps its own argument, terminal, prerequisite and enforcement checks without ordinary missing-setup admission
- **AND** help still takes precedence and qualification still cannot execute a supplied application command

#### Scenario: Invalid network mode rejected
- **WHEN** `CLAUDE_CONTAINER_NETWORK` is set to an unrecognized nonempty value
- **THEN** the wrapper exits with status 1 before any engine query or state creation and names `offline, mirror, provider, or unrestricted`
