# network-egress Delta

## ADDED Requirements

### Requirement: Qualification preflight resolves host-backed state and guest storage
Restricted preflight and local qualification SHALL resolve default shared configuration and shared directories through host-sandbox-aware helpers (`WRAPPER_HOST_SANDBOX_DIR`), validate every active guest cache and scratch bind source and any optional `--mirror-cache` directory against protected release, policy, egress runtime, and agent-writable mounts, bind mirror cache mode into the protected proxy manifest, and forbid `--mirror-cache` during qualification probes.

#### Scenario: Qualification on Podman Machine honors host sandbox root
- **WHEN** `network/qualify.py` builds the writable path set while `WRAPPER_HOST_SANDBOX_DIR` is active
- **THEN** it resolves the wrapper's default configuration directory and shared directories under `WRAPPER_HOST_SANDBOX_DIR` instead of `$HOME`
- **AND** it does not pass sibling wrapper paths or `shared/.agents` as writable

#### Scenario: Preflight rejects overlap between protected assets and guest cache or scratch
- **WHEN** restricted preflight receives guest cache or scratch writable bind paths alongside protected release, policy, or egress runtime files
- **THEN** sibling subdirectories under the session scratch root (`home/`, `work/`, `scratch-dirs/`, `session/`) pass overlap validation without false conflicts against protected release, policy, `release_stage`, or egress runtime paths
- **AND** any writable guest cache or scratch path overlapping a protected release, policy, or egress runtime path fails preflight before container creation

#### Scenario: Preflight rejects trusted mirror cache overlapping agent-writable or protected paths
- **WHEN** `network/session.py` or `network/control.py` receives `--mirror-cache` pointing at a symlink, non-`0700` directory, or a path overlapping any agent `--writable` mount, workspace, state, guest project cache, scratch, installation, policy, CA bundle, or egress runtime directory
- **THEN** preflight fails before proxy or agent container creation without mutating the directory

#### Scenario: Qualification probes reject persistent mirror cache binding
- **WHEN** `network/session.py` is invoked with `--probe` together with `--mirror-cache` (or `--mirror-cache-readonly`), or when a proxy container's `EGRESS_MIRROR_CACHE` / `EGRESS_MIRROR_CACHE_RO` environment disagrees with `/config/manifest.json`
- **THEN** startup fails closed before agent execution without starting the session

## MODIFIED Requirements

### Requirement: Single protected agent profile
All agent-specific values used by the shared network sandbox, launcher and setup components SHALL come from one data-only agent profile and its provider policy file. The agent launcher part SHALL mirror them for the launcher and SHALL be checked against them. Examples:
- wrapper and variable names, including `HULL_AMBER_AGENTS_DIR`;
- images and labels;
- installation and state names;
- native configuration and credential variables;
- the in-container application path (`native.exec`) and executable temporary storage (`native.exec_tmp`);
- the optional guest cache directories (`native.cache_dirs`, entries `{path, exec=false}`) and guest scratch directories (`native.scratch_dirs`, a list of paths);
- authentication assistance and policy profiles.

The profile SHALL NOT select who builds the runtime image. The profile SHALL be schema-validated, trusted-path checked and outside agent-writable mounts.

#### Scenario: Invalid or unprotected profile
- **WHEN** the profile is missing, malformed, has duplicate or unknown keys, fails field validation, or is reachable through a writable workspace or state mount or an escaped symlink
- **THEN** setup, qualification and restricted startup fail before the agent runs, identify the profile, and do not fall back to built-in defaults

#### Scenario: Profile not taken from the workspace
- **WHEN** the current workspace contains a file with the profile's name or layout
- **THEN** the wrapper uses only the profile in its protected installation or checkout and ignores the workspace copy

#### Scenario: Obsolete or mistyped launcher fields
- **WHEN** the profile declares `install.runtime_build`, a relative `native.exec` or a non-boolean `native.exec_tmp`
- **THEN** profile validation fails naming the field

#### Scenario: Valid guest cache and scratch directories
- **WHEN** a profile declares `native.cache_dirs` with `[{"path": ".local/share/tool", "exec": true}]` and `native.scratch_dirs` with `[".local/share/tool/log"]`
- **THEN** profile validation accepts both fields and defaults an omitted `exec` key to `false`

#### Scenario: Invalid or overlapping guest cache or scratch directories
- **WHEN** `native.cache_dirs` or `native.scratch_dirs` contains an absolute path, `..`, duplicate entries, unknown keys, a non-boolean `exec`, `.agents`, or an entry equal to a `native.shared_dirs` path or the profile's own config directory
- **THEN** profile validation fails naming the invalid field and entry
