## MODIFIED Requirements

### Requirement: Profile-bound restricted identity
The agent profile, its provider policy file, the shared launcher core and the agent launcher part SHALL be part of the protected code identity recorded in local qualification reports. Restricted preflight SHALL require each of them to be a protected file. Any change to one of them SHALL invalidate matching qualification evidence.

#### Scenario: Profile changed after qualification
- **WHEN** the installed profile or provider policy differs from the one recorded in the current qualification report
- **THEN** a protected managed launch obtains new evidence through the fixed gate for the effective profile and policy before starting
- **AND** a direct launch outside managed bootstrap is refused with setup or requalification guidance until a current report exists

#### Scenario: Writable launcher core
- **WHEN** `launcher/core.sh` or `agent/launcher.sh` in the installation is writable by others or reachable through a writable mount
- **THEN** restricted preflight fails naming the file
