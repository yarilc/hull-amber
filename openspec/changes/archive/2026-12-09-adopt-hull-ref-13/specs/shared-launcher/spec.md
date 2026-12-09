## MODIFIED Requirements

### Requirement: Claude agent launcher part
`agent/launcher.sh` SHALL hold Claude's profile data for the core, consistent with `agent/profile.json` and `agent/policies/default.json`, including a credential entry for each policy profile. Provider-only settings SHALL be declared there. Its only hook SHALL be `agent_approval_bypass`, turning `HULL_AMBER_YOLO` into `--dangerously-skip-permissions`; that variable's help SHALL be static text in `agent/help.txt`, rendered into `help/main.txt`. No `agent_help` hook SHALL remain.

#### Scenario: Profile and launcher part disagree
- **WHEN** `agent/launcher.sh` and `agent/profile.json` or the default policy declare different values for the same property
- **THEN** the shared alignment test fails naming the property

#### Scenario: Credential entries
- **WHEN** the alignment test reads `AGENT_CREDENTIALS`
- **THEN** it lists `anthropic-api=ANTHROPIC_API_KEY` and `anthropic-account=` with an empty credential

#### Scenario: Provider-only settings
- **WHEN** a provider session starts
- **THEN** it receives `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`, `DISABLE_AUTOUPDATER=1`, `DISABLE_TELEMETRY=1`, `DISABLE_ERROR_REPORTING=1`, `ENABLE_CLAUDEAI_MCP_SERVERS=false` and `CLAUDE_CODE_DISABLE_ARTIFACT=1`
- **AND** offline and unrestricted sessions receive none of them from the agent part

#### Scenario: No other agent code
- **WHEN** the core runs Claude's agent part
- **THEN** every hook other than `agent_approval_bypass` uses the core default

#### Scenario: Help documents the approval bypass
- **WHEN** `--hull-help` runs
- **THEN** it lists `HULL_AMBER_YOLO` with `--dangerously-skip-permissions` after the common variables and without running agent code

#### Scenario: Leftover help hook
- **WHEN** `agent/launcher.sh` still defines `agent_help`
- **THEN** the alignment check fails and names `agent/help.txt` as the place for its text

### Requirement: PowerShell files pass PSScriptAnalyzer and logic tests
The shim and Windows entry SHALL pass PSScriptAnalyzer at warning level with a pinned analyzer version, and shim logic tests SHALL pass on PowerShell 7. The reference check SHALL run both without network on any checkout, selecting `HULL_POWERSHELL_IMAGE`, then a registered `powershell` toolchain image (`--pull=never`), then the `tools/powershell.Containerfile` fallback, enforcing `-RequiredVersion` for the pinned analyzer. Windows PowerShell 5.1 SHALL be validated on Windows and logged.

#### Scenario: New analyzer finding
- **WHEN** a change to the shim introduces a PSScriptAnalyzer warning
- **THEN** the reference check fails naming the file and line

#### Scenario: Shim logic regression
- **WHEN** a change breaks argument encoding, environment selection or a refusal rule
- **THEN** the shim logic tests fail without a Windows host

#### Scenario: Offline session with registered powershell toolchain
- **WHEN** the reference check runs in an offline session whose `/toolchains/index.json` registers a `powershell` image present in the session container engine
- **THEN** the check uses that image with `--pull=never --network=none`, verifies the exact pinned `PSScriptAnalyzer` version, and runs without network access or building `tools/powershell.Containerfile`

#### Scenario: Explicit HULL_POWERSHELL_IMAGE override missing locally
- **WHEN** `HULL_POWERSHELL_IMAGE` names an image that does not exist in `podman`
- **THEN** the reference check exits non-zero before attempting any network download or image build

#### Scenario: Toolchain image carries wrong PSScriptAnalyzer version
- **WHEN** the selected PowerShell image does not contain the exact pinned `PSScriptAnalyzer` version
- **THEN** `Import-Module PSScriptAnalyzer -RequiredVersion <pinned>` fails closed and the reference check exits non-zero

#### Scenario: Windows PowerShell 5.1 validation
- **WHEN** a reference tag changes the shim, the bootstrap or the Windows entry
- **THEN** the validation log records the Windows host check of that tag on Windows PowerShell 5.1

## ADDED Requirements

### Requirement: Bounded agent hooks
The core SHALL call agent code only through the documented hooks `agent_validate`, `agent_approval_bypass`, `agent_command_args`, `agent_environment`, `agent_mounts` and `agent_build_args`, each at its documented point. A missing hook SHALL fall back to the core default. The core SHALL refuse a hook output outside its contract and SHALL stop with the hook's name when a hook fails. No hook SHALL run during shutdown or help.

#### Scenario: Agent part without hooks
- **WHEN** `agent/launcher.sh` defines none of the hooks
- **THEN** the session runs with the core's default behavior

#### Scenario: Hooks never see session identity
- **WHEN** the fixture agent part records the variables visible to each hook
- **THEN** none contains the session token or the container ID

#### Scenario: Hook output outside its contract
- **WHEN** a hook returns a writable bind, a mount over `/tmp`, `/run`, the workspace, the home or another mount, a malformed tmpfs size, or a variable name the core sets
- **THEN** the core refuses to start the session and names the hook

#### Scenario: Leftover help hook
- **WHEN** a wrapper's `agent/launcher.sh` still defines `agent_help`
- **THEN** the alignment check fails and names `agent/help.txt` as the place for its text
- **AND** the core never calls the function

## ADDED Requirements

### Requirement: Static agent help text
Each wrapper SHALL keep the help of its agent-specific variables as static text in `agent/help.txt`. That text SHALL appear in `--hull-help` after the common variables on the Linux, macOS and Windows entries, without running agent code.

#### Scenario: Agent help on every platform
- **WHEN** a wrapper's `agent/help.txt` documents its agent-specific variables
- **THEN** the Linux, macOS and Windows entries print that text after the common variables in `--hull-help`

#### Scenario: Wrapper without agent help
- **WHEN** a wrapper's `agent/help.txt` is empty
- **THEN** `--hull-help` prints the common help without an agent part
