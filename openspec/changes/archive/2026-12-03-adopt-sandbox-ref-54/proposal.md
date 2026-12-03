# Proposal

## Why

Claude is on `sandbox-ref-38`. The reference has published sixteen tags since then, and `sandbox-ref-54` is the release the operator picked for the wrappers' adoption. The tags bring:
- the macOS launcher;
- SELinux support for sessions, toolchains, the CA bundle and qualification;
- aarch64 qualification;
- templated user documentation;
- the removal of the bundled catalogs;
- the narrow adoption perimeter;
- the launcher's retry of a released container name.

Claude is the pilot: its adoption sets the pattern the other four wrappers follow.

## What Changes

- **Shared files.** `tools/propagate.py --apply` copies `sandbox-ref-54`:
  - 36 files modified, 3 added (`launcher/macos/entry.py`, `launcher/macos/guest.py`, `tests/test_macos_launcher.py`) and 12 removed (`setup/mirror-catalog/`, `setup/toolchain-catalog/`);
  - the `tests/test_reference_copy.py` manifest;
  - the current-state references in `docs/network-contract.md`.
- **The thin Bash entry.** `claude-container.sh` gains the reference's Darwin dispatch, so its text again matches the reference entry under Claude's name.
- **Templated documentation.** `README.md` and `docs/{linux,macos,mirrors,security,toolchains,windows}.md` are rendered from the reference templates with Claude's profile. The current 1553-line `README.md` is replaced. Claude-specific content that the templates do not carry moves to a new `agent/readme-notes.md`, which the templates include:
  - subscription and OAuth sign-in;
  - permission bypass;
  - the documentation MCP host;
  - telling the agent about toolchains.
- **The narrow adoption perimeter** (`docs/propagation.md` step 2, first adoption):
  - `tests/run-runtime.sh --wrapper` runs `tests/test_wrapper.py` only;
  - `tests/test_network_runtime.py` keeps Claude's 5 agent-specific cases, and `test_provider_uses_real_proxy_and_cleans_resources`, which the shared `tests/test_guard.py` instantiates by name. It drops the other 18 cases that `docs/launcher-test-map.md` assigns to the reference, and the catalog case that map marks obsolete since `sandbox-ref-49`. Its installation copies the qualified shared code (`SHARED_CODE`) instead of a hand-written list;
  - `tests/test_runtime.py` names each run's workspace uniquely, and `RuntimeTests` sets `TMPDIR` to its native volume;
  - `AGENTS.md` "Testing Guidelines" follows the checklist instead of rerunning the shared launcher tests on every change.
- **Review and parity.**
  - The plan's 17 review lines are checked. `docs/network-contract.md:231` cites a dropped case and moves to the reference's coverage.
  - Claude's parity cell moves to `sandbox-ref-54`. Copying the row to the other repositories waits for the end of the five adoptions.
- **Images in the session.** `localhost/claude-guard-toolchain:development` and `localhost/claude-code:latest` are built in this session, so the checklist's runtime modes run here.

## Capabilities

### New Capabilities

- `macos-launcher`: the agent-neutral macOS launcher that `launcher/macos/` brings, with Claude's names.

### Modified Capabilities

Each takes the `sandbox-ref-54` text of the reference requirements changed since `sandbox-ref-38`, with Claude's names and Claude's own additions kept:
- `container-isolation`: SELinux launch inputs, verified budgets, and the isolation and runtime-policy documentation;
- `container-launcher`: the released-name retry, hardening documentation, and the leftover delegation refusal;
- `container-setup`: confined guard compilation and SELinux labels for wrapper-owned directories, with mode-specific preparation;
- `dependency-mirror`: the operator-managed library and RPM signatures without bundled catalogs;
- `host-ca-trust`: the staged read-only bundle;
- `network-egress`: the architecture-bound guard identity, SELinux egress and offline qualification, proxy exit before readiness, and the platform and IPC requirements;
- `session-container-engine`: engine documentation and hardening exceptions;
- `shared-launcher`: the macOS launcher, the launch matrices, and the grouped and bounded launcher tests;
- `toolchain-library`: SELinux labels, archive downloads, operator recipes, documentation; the release catalog is removed;
- `workspace-mounts`: parent-directory documentation.

## Impact

**Changed:**
- the shared files and the manifest;
- `claude-container.sh`;
- `README.md` and `docs/*.md` (rendered), and the new `agent/readme-notes.md`;
- `tests/run-runtime.sh`, `tests/test_network_runtime.py` and `tests/test_runtime.py`;
- `AGENTS.md`, `docs/network-contract.md`, `docs/validation.md`;
- the specs above.

**Unchanged:**
- Claude's image inputs, profile and policy;
- the reference and the other wrappers.

Host runs come with the release (`tools/adoption-run.sh` on WSL and Rocky 9), and so do Windows PowerShell 5.1 and an Apple Silicon session.
