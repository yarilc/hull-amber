# claude-wrapper Specification

## Purpose

Defines the Claude wrapper's own agent rules: its approval preference, authentication profiles and authenticated account-profile evidence.

## Requirements

### Requirement: Independent approvals
`HULL_AMBER_YOLO` SHALL control only the `--dangerously-skip-permissions` argument that Claude's approval-bypass hook adds in Claude mode.

#### Scenario: Enabled YOLO adds the flag
- **WHEN** the operator enables `HULL_AMBER_YOLO` for a Claude session
- **THEN** the wrapper adds `--dangerously-skip-permissions`

#### Scenario: Native permissions explicitly supplied
- **WHEN** YOLO is disabled but a native permission flag is passed directly to Claude
- **THEN** the wrapper forwards that argument without claiming to enforce native approvals
- **AND** disabled YOLO overrides neither native CLI arguments nor saved permission settings

### Requirement: Separate Claude authentication profiles
Provider mode SHALL require a named protected profile. `anthropic-api` SHALL allow only `api.anthropic.com:443` as its base destination. `anthropic-account` SHALL separately authorize only the measured account hosts needed inside the container. A provider session SHALL forward `ANTHROPIC_API_KEY` by name only when the selected policy profile is `anthropic-api` and the variable is set.

#### Scenario: API and account inventories
- **WHEN** API authentication is selected
- **THEN** account login and unrelated development/feature hosts are denied
- **AND** the account profile allows exactly `api.anthropic.com` and `platform.claude.com` on 443, with SSO destinations only for its selected login method

#### Scenario: Removed account hosts are denied
- **WHEN** an account-profile session opens a CONNECT tunnel to `claude.ai` or `claude.com`
- **THEN** the proxy denies it with a policy reason and records only the sanitized host, port and reason
- **AND** no policy is extended automatically

#### Scenario: Account credentials without an API key
- **WHEN** provider mode selects the account profile with usable existing account credentials and no ANTHROPIC_API_KEY
- **THEN** the wrapper does not require an API key to start that account session
- **AND** the same outer destination and IPC restrictions apply

#### Scenario: API key follows the selected profile
- **WHEN** `ANTHROPIC_API_KEY` is set on the host
- **THEN** a provider session with `anthropic-api` receives it by name
- **AND** a provider session with `anthropic-account` does not receive it, not even through `HULL_AMBER_ENV_VARS`

### Requirement: Authenticated account-profile reduction evidence
An account-profile host reduction SHALL count as accepted only after operator-run checks pass through the restricted wrapper. These are a fresh isolated login, an ordinary request and a refresh after expiry, with the narrowed profile and no other change. The sanitized denial records SHALL be reviewed. Automated tests SHALL NOT use real credentials.

#### Scenario: Narrowed profile passes
- **WHEN** login, an ordinary request and a refresh succeed under the narrowed profile with no denial of an Anthropic host
- **THEN** the validation record stores the CLI version, policy revision, results and the absence of denials, without credentials, URLs or bodies

#### Scenario: Narrowed profile fails
- **WHEN** any check fails or a denial names a removed host
- **THEN** the measured denials are recorded
- **AND** the account profile is restored to its previous host set under a new revision instead of being broadened automatically at runtime

### Requirement: Runtime image entrypoint and home
The runtime image SHALL use `claude` as its entrypoint with `HOME=/hull-home` and `CLAUDE_CONFIG_DIR=/hull-home/.claude`, and `/workspace` as the working directory. Its home SHALL be created in a layer and contain no baked-in credentials.

#### Scenario: Image entrypoint and home
- **WHEN** a container starts from the runtime image
- **THEN** its entrypoint is `claude`, `HOME` is `/hull-home`, and `CLAUDE_CONFIG_DIR` is `/hull-home/.claude`
