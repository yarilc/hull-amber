# Proposal

## Why

Claude Container pins `sandbox-ref-54` and still asks the full setup questionnaire on every installation. Adopting `sandbox-ref-55` brings the shorter setup and keeps the full questionnaire available for administrators.

## What Changes

- Adopt the nine changed shared files from `sandbox-ref-55` (`22391588aaca1e6d65092c23850324059a534f8a`) through the reference propagation tool. Update the copy manifest, current contract references and generated Claude guides.
- **BREAKING** Make `--container-setup` the basic workflow. It uses Claude's provider mode, records first-use provider and mirror acknowledgements separately, asks for resource limits and optional host CA trust, enables Claude's YOLO setting and applies the refresh plan. Add `--container-advanced-setup` for the previous configuration choices.
- Route both setup flags through Linux, Windows and macOS, with basic setup used by Windows `--container-install`. Use guest-local defaults and identify which filesystem supplies the CA bundle.
- Adapt Claude-owned setup tests and guidance for the two workflows. Keep the existing identical-path native staging coverage for runtime CA bundles.

## Capabilities

### New Capabilities

### Modified Capabilities

- `container-setup` — Basic and advanced questionnaires, persistent network acknowledgement, service selection and maintenance.
- `macos-launcher` — Both setup commands use the protected guest installation and managed host command.
- `windows-launcher` — Both setup commands reach the selected WSL distribution.
- `windows-installation` — Windows install starts basic setup and keeps both commands available from the installed copy.

## Impact

Claude's managed setup and wrapper-owned acceptance tests change. The reference manifest moves as one unit. Claude's agent profile, account and API methods, and ordinary launch behavior remain governed by their existing contracts.
