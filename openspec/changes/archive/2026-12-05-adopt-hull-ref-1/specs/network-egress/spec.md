# Spec Delta

## MODIFIED Requirements

### Requirement: Operator-selected runtime modes
The wrapper SHALL accept `HULL_AMBER_NETWORK=offline|mirror|provider|unrestricted` from explicit operator configuration or validated managed preferences. An unset or empty effective mode SHALL select `provider`, stopping with setup guidance if provider settings are missing. `mirror` SHALL require explicit selection or a validated saved choice. Other values SHALL fail before image operations. Only explicit `unrestricted` SHALL remove the runtime boundary; agent-writable files SHALL NOT broaden it.

#### Scenario: Default and invalid selection
- **WHEN** an ordinary invocation leaves the effective mode unset or empty
- **THEN** it runs in provider mode with every provider check, or receives setup guidance when the provider settings are missing
- **AND** an unknown nonempty mode fails with the invalid-mode diagnostic without image operations or agent startup

#### Scenario: Policy cannot escalate itself
- **WHEN** workspace settings, application state, or commands request a broader policy or remove proxy variables
- **THEN** the running session retains its operator-selected outer boundary

#### Scenario: Explicit offline operation
- **WHEN** an operator explicitly chooses offline mode or a validated managed launcher supplies saved offline mode
- **THEN** the wrapper applies all existing restricted platform, protected-installation, guard and qualification requirements
- **AND** the resulting session cannot reach external services, including the Claude API

#### Scenario: Explicit provider or unrestricted operation
- **WHEN** an operator explicitly chooses provider or unrestricted mode, or the validated managed launcher supplies that saved choice
- **THEN** the mode retains its existing policy, authority, prerequisite and separate maintenance requirements
- **AND** failed restricted preparation never falls back to unrestricted networking

#### Scenario: Explicit mirror operation
- **WHEN** an operator explicitly chooses mirror mode, or the validated managed launcher supplies that saved choice
- **THEN** the mode applies restricted guard, protected-installation, mirror service and qualification requirements without provider policy or authentication
- **AND** failed restricted preparation never falls back to unrestricted networking

#### Scenario: Qualification is not an ordinary session
- **WHEN** the standalone fixed qualification operation is invoked with no effective network mode
- **THEN** it qualifies the mode the launcher resolved from the profile with its protected fixtures
- **AND** neither that operation nor its internal probe admits an arbitrary application command or bypasses enforcement

#### Scenario: Toolchains or workspace request mirror profiles in offline mode
- **WHEN** the effective mode is offline and a workspace or toolchain names mirror profiles
- **THEN** the session starts without the mirror, relay egress descriptor or external access

### Requirement: Client compatibility does not establish enforcement
Provider mode SHALL set consistent uppercase/lowercase HTTP/HTTPS proxy values and narrowly scoped loopback bypasses, clearing conflicting inherited and image defaults including alternate proxy variables. Unsetting or ignoring them SHALL NOT create a direct route. TLS trust SHALL preserve the existing single-file opt-in host CA contract.

#### Scenario: Client bypass and incompatible transport
- **WHEN** a command clears proxy variables, uses a wildcard bypass, or requires an unsupported transport
- **THEN** direct egress still fails and no automatic direct fallback or TLS relaxation occurs

#### Scenario: Host CA off and on
- **WHEN** provider mode runs with host CA trust unset and then enabled with `1`
- **THEN** the first run has no host CA mount or wrapper CA variables
- **AND** the second has only the read-only bundle at `/hull-home/ca/bundle.pem` and the four existing CA variables pointing there

### Requirement: Separate Claude authentication profiles
Provider mode SHALL require a named protected profile. `anthropic-api` SHALL allow only `api.anthropic.com:443` as its base destination. `anthropic-account` SHALL separately authorize only the measured account hosts needed inside the container. SSO, optional features, third-party clouds, and gateways SHALL require distinct explicit additions or profiles with dated inventories. A provider session SHALL forward `ANTHROPIC_API_KEY` by name only when the selected policy profile is `anthropic-api` and the variable is set.

#### Scenario: API and account inventories
- **WHEN** API authentication is selected
- **THEN** account login and unrelated development/feature hosts are denied
- **AND** the account profile allows exactly `api.anthropic.com` and `platform.claude.com` on 443, with SSO destinations only for its selected login method

#### Scenario: Removed account hosts are denied
- **WHEN** an account-profile session opens a CONNECT tunnel to `claude.ai` or `claude.com`
- **THEN** the proxy denies it with a policy reason and records only the sanitized host, port and reason
- **AND** no policy is extended automatically

#### Scenario: Operator needs a removed host
- **WHEN** an operator needs `claude.ai` or `claude.com` in a session
- **THEN** that requires a separately named profile in an operator policy
- **AND** the exact base `anthropic-account` profile cannot be extended in place

#### Scenario: Account credentials without an API key
- **WHEN** provider mode selects the account profile with usable existing account credentials and no ANTHROPIC_API_KEY
- **THEN** the wrapper does not require an API key to start that account session
- **AND** the same outer destination and IPC restrictions apply

#### Scenario: API key follows the selected profile
- **WHEN** `ANTHROPIC_API_KEY` is set on the host
- **THEN** a provider session with `anthropic-api` receives it by name
- **AND** a provider session with `anthropic-account` does not receive it, not even through `HULL_AMBER_ENV_VARS`

### Requirement: Residual exfiltration disclosure
Provider help, setup guidance, the README and the network contract SHALL state that destination and SNI binding cannot distinguish the operator's credentials from attacker-supplied ones. Each allowed host can therefore receive workspace data sent with a foreign API key or account. The documentation SHALL name the hosts of each base profile. It SHALL NOT present the disclosure or the host reduction as preventing this channel. The launcher core SHALL print the provider help from the profile and the default policy, so the help names the same hosts the policy allows.

#### Scenario: Operator reads the provider limits
- **WHEN** an operator reads the provider help, README or network contract
- **THEN** the foreign-credential channel is described for `api.anthropic.com` and every other allowed host of the selected profile
- **AND** the text states that only offline mode removes the channel

#### Scenario: Help follows the policy
- **WHEN** `--hull-help` runs
- **THEN** the provider disclosure names `api.anthropic.com` for `anthropic-api` and `api.anthropic.com` and `platform.claude.com` for `anthropic-account`, as listed in `agent/policies/default.json`

### Requirement: Private runtime hierarchies admit only verified read-only masks
Before agent code runs, the restricted bootstrap SHALL reject every nested mount below `/tmp`, `/run` and `/var/tmp`, except the engine metadata file `/run/.containerenv`, the provider runtime `/run/hull-egress` and `/run/secrets` when it is a `tmpfs` whose per-mount options are read-only. A writable or non-tmpfs `/run/secrets` SHALL be rejected like any other nested mount.

#### Scenario: Read-only secrets mask
- **WHEN** a restricted session starts with the read-only tmpfs mask at `/run/secrets`
- **THEN** the bootstrap accepts the layout and the agent starts

#### Scenario: Writable secrets mount
- **WHEN** `/run/secrets` is a writable mount, for example the engine default without the mask
- **THEN** startup stops with the nested private IPC mount diagnostic before agent code runs

#### Scenario: Other nested mount
- **WHEN** any other host or tmpfs mount appears below `/tmp`, `/run` or `/var/tmp`, read-only or not
- **THEN** startup stops before agent code runs

## ADDED Requirements

### Requirement: Shared components match the hull-core reference copy
The shared `network/` and `setup/` components and the shared tests SHALL stay byte-identical to the `hull-core` reference at the tag recorded in `tests/test_reference_copy.py`, with that tag's commit and the SHA-256 of every copied file. A shared defect SHALL be fixed in `hull-core` and adopted under a new tag, never edited here.

#### Scenario: Copied file changed locally
- **WHEN** a shared file differs from its SHA-256 recorded for the reference tag, or a shared directory gains an unlisted file
- **THEN** the reference-copy test fails naming the file

#### Scenario: Sibling reference checkout
- **WHEN** a `hull-core` checkout with the recorded tag sits next to this repository
- **THEN** the reference-copy test checks that the tag resolves to the recorded commit and that the shared files equal that tag

#### Scenario: Adoption of a new tag
- **WHEN** an operator runs `tools/propagate.py` from `hull-core` against this repository
- **THEN** the tool accepts it as an adopter of the recorded tag and updates the shared files, the manifest and the current-state references on a new branch

## REMOVED Requirements

### Requirement: Shared components match the sandbox-container reference copy

**Reason**: Its name or one of its scenario titles names an identifier from before the hull rename, and a MODIFIED requirement cannot rename either; the requirement returns under a new name with the renamed content.

**Migration**: None. The added requirement "Shared components match the hull-core reference copy" keeps the same behavior under the hull names.
