# Proposal

## Why

`hull-core` released `hull-ref-13` (commit `48971b7`) with project egress ACLs
and a traffic log, expanded cross-platform help, the OpenSpec CLI moved out of
the runtime image into the operator toolchain library, an ephemeral home that
starts empty (`notmpcopyup`), and a shared PowerShell check. This wrapper runs
the shared launcher, network and setup code byte-for-byte from the adopted tag,
so it must adopt the release and keep its own image, help, profile and tests
aligned with it.

## What Changes

- Adopt `hull-ref-13` with `tools/propagate.py` from `hull-ref-12`: the shared
  files, new client helper and libraries, the `tests/test_reference_copy.py`
  manifest, rendered guides and the parity table row. No wrapper shares a new
  host directory and no runner gains `--shared`.
- **Help migration.** Replace the `agent_help` hook in `agent/launcher.sh` with
  static text in `agent/help.txt`, copied verbatim from the hook's `printf`
  strings, and re-render `help/` from the reference templates. The alignment
  test now fails if the hook returns.
- **OpenSpec packaging migration.** Drop the `OPENSPEC_VERSION` argument, the
  `NODE_EXTRA_CA_CERTS` build export used only for the npm steps, and the
  `@fission-ai/openspec` install from `Containerfile`, keeping the Claude Code
  CLI install and the Debian HTTPS bootstrap. Update `tests/test_image_pins.py`,
  `tests/image-smoke.sh` and `tests/test_runtime.py` to assert that `openspec`
  is absent instead of checking its pinned version.
- Remove `.config/openspec` from `agent/profile.json` `native.shared_dirs` and
  from `AGENT_SHARED_DIRS` in `agent/launcher.sh`; the family reserved-path
  table already lists no shared directory for this wrapper. Update the
  hand-written documentation and identifier scan that still name the old
  shared directory or an unscanned shared file.
- Synchronize the wrapper's main specs with the delta specs of the applicable
  reference changes, and record the session verification in `docs/validation.md`.

## Capabilities

### New Capabilities

None. The traffic-log and project-ACL capabilities, the wrapper help
capability and the toolchain-state capability of the reference are not in this
wrapper's spec set; their behavior reaches it through the shared code and its
existing capabilities.

### Modified Capabilities

- `dependency-mirror`: project ACL `web` routes on approved read-only requests.
- `macos-launcher`: help without a machine and management-command help.
- `shared-launcher`: static agent help text, no `agent_help` hook, and the
  shared PowerShell check.
- `windows-launcher`: help with the machine stopped and management-command help.
- `container-isolation`: capability-free agent containers and `notmpcopyup` on
  the ephemeral home.
- `persistent-state`: no host OpenSpec directory in shared state, and the
  wrapper's state variable names.
- `runtime-image`: no OpenSpec CLI in the image, with the pinned Claude Code
  CLI retained.
- `toolchain-library`: toolchain command, host-persisted recipes and mirror
  profile declarations.

## Impact

Shared `network/`, `setup/`, `launcher/` and shared test files change by tag;
`Containerfile`, `agent/`, `help/`, `docs/`, the rendered guides, the wrapper
image tests and the main specs change locally. Existing installations keep
their state; no runner behavior is removed. Checks that need the wrapper
images or a Windows/WSL host stay pending after closure.
