## MODIFIED Requirements

### Requirement: Runtime image inputs are pinned
The image recipe SHALL install no OpenSpec CLI and no npm package other than the pinned `@anthropic-ai/claude-code` recorded in the repository. It SHALL reference the base image by registry digest, using the same pinned base as the other agent wrappers. No floating tag, `latest` specifier or version range SHALL select an image input.

#### Scenario: Build uses recorded versions
- **WHEN** the image is built under explicit maintenance authorization
- **THEN** the base layer comes from the recorded digest
- **AND** `openspec` is not on the image's `PATH` and the only global npm package besides the base image's own `npm` and `corepack` is the pinned Claude Code CLI

#### Scenario: Unpinned input is rejected by tests
- **WHEN** the recipe references the base image without a digest, installs an npm package other than the pinned Claude Code CLI, or reintroduces an OpenSpec version argument
- **THEN** the credential-free unit suite fails and names the violation

### Requirement: Image package sources use verified HTTPS
The runtime image recipe SHALL fetch Debian packages only from `https://` sources, with TLS peer verification enabled for every fetch. The build SHALL NOT require outbound port 80 and SHALL NOT fall back to plain HTTP. The built image SHALL keep HTTPS Debian sources.

#### Scenario: Host blocks outbound port 80
- **WHEN** the runtime image is built under maintenance authorization on a host where outbound TCP 80 is blocked and HTTPS to the Debian and container registries is reachable
- **THEN** the build completes

#### Scenario: Built image keeps HTTPS sources
- **WHEN** a user inspects the Debian source configuration inside a container started from the runtime image
- **THEN** every Debian source URI uses `https://`

#### Scenario: Insecure transport is rejected by tests
- **WHEN** the recipe uses a plain-HTTP Debian source or disables apt TLS peer or host verification
- **THEN** the credential-free unit suite fails and names the violation

### Requirement: Version updates follow explicit maintenance
Documentation SHALL describe the update procedure:
- change the recorded Claude Code version or base digest;
- rebuild with exact `HULL_AMBER_MAINTENANCE=1`;
- revalidate the endpoint inventory when the CLI changes;
- rerun setup or qualification;
- record the outcome in the validation record.

Runtime sessions SHALL NOT update the pinned inputs. OpenSpec SHALL come from the operator toolchain library, never from an image version.

#### Scenario: Maintainer updates the CLI
- **WHEN** a maintainer follows the documented procedure to move to a new CLI version
- **THEN** the procedure requires maintenance authorization for the build, a dated validation entry and requalification of restricted installations

#### Scenario: OpenSpec comes from the toolchain library
- **WHEN** an operator registers the OpenSpec toolchain kit and starts a session
- **THEN** the image stays unchanged and the toolchain's declared state persists in the private toolchain state directory
