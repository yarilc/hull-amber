## MODIFIED Requirements

### Requirement: Agent containers drop all capabilities and privilege gains
Every agent container SHALL drop all Linux capabilities and enable container-level no-new-privileges, in all network modes, in Claude and shell mode, and when the session has a container engine. The wrapper SHALL NOT add a capability back to resolve an incompatibility. A tool that needs a capability SHALL be documented as unsupported.

#### Scenario: Unrestricted Claude session starts
- **WHEN** an explicitly unrestricted Claude or shell session starts with shared or isolated state
- **THEN** its container has zero inheritable, permitted, effective, bounding and ambient capabilities and no-new-privileges set
- **AND** Claude, Bash and Git run with caller-owned persistence

#### Scenario: Engine client works without capabilities
- **WHEN** a session with a container engine runs `podman info` and creates a child container through its `CONTAINER_HOST`
- **THEN** the client succeeds without capabilities in the agent container
- **AND** the documentation states the engine container's own hardening exceptions

#### Scenario: Incompatible tool is documented, not re-privileged
- **WHEN** a tool inside the session fails only because capabilities or privilege gains are unavailable
- **THEN** the wrapper adds no capability and does not disable no-new-privileges
- **AND** the limitation is recorded in the validation record

## ADDED Requirements

### Requirement: Ephemeral home disables image copy-up

When a session mounts an ephemeral home tmpfs in shared-state or read-only-state mode, the mount SHALL disable image copy-up (`notmpcopyup`) so the ephemeral home starts empty and never inherits files, caches, or root-owned directories from the image layer below nested state mounts.

#### Scenario: Ephemeral home does not copy image-layer files

- **WHEN** a session starts in shared-state or read-only-state mode with an ephemeral home tmpfs and a nested mount below `$AGENT_HOME` (such as `$AGENT_HOME/.config/<dir>`)
- **THEN** the ephemeral home tmpfs is mounted with `notmpcopyup` and starts without image-layer content
- **AND** the runtime creates intermediate mount-point directories traversable by the non-root caller so the nested mount remains accessible
