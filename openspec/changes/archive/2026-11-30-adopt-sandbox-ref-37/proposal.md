# Proposal

## Why

Claude currently adopts `sandbox-ref-36` (`ce2c9d2`). Reference tag `sandbox-ref-37` (`be37568`) introduces the read-only dependency mirror (`mirror` mode plus `/mirror/` coexistence in `provider` mode, `--container-mirror` library management with public `rocky9`/`al2023` catalogs, and Maven/PyPI/npm/Cargo/Go/RPM routes), fixes build-context self-containment and Windows drive operator profile imports, and ensures host Python 3.9 `--container-mirror verify` compatibility. Adopting `sandbox-ref-37` brings these shared capabilities and fixes to `claude-container` while keeping shared components byte-identical to the reference.

## What Changes

- **Adopt `sandbox-ref-37` shared files via `tools/propagate.py`.** Apply `sandbox-ref-36` → `sandbox-ref-37` (`be3756828e78aef03770ad8ad9d273051bfe2311`) from `sandbox-container`:
  - **Modify 33 shared files:** `launcher/core.sh`, `launcher/windows/core.ps1`, `network/.containerignore`, `network/Containerfile`, `network/README.md`, `network/control.py`, `network/guard.c`, `network/mux.py`, `network/policy.py`, `network/proxy.py`, `network/qualification_probe.py`, `network/qualification_proxy.py`, `network/qualification_records.py`, `network/qualify.py`, `network/relay.py`, `network/revisions.py`, `network/session.py`, `setup/common.py`, `setup/launch.py`, `setup/setup.py`, `setup/smoke.py`, `setup/toolchains.py`, `tests/mux_fault_boundary.py`, `tests/test_alignment.py`, `tests/test_guard.py`, `tests/test_launcher.py`, `tests/test_mux.py`, `tests/test_network_policy.py`, `tests/test_qualification.py`, `tests/test_session.py`, `tests/test_setup.py`, `tests/test_toolchains.py`, and `tests/windows/shim_tests.ps1`.
  - **Add 10 shared files:** `network/mirror.py`, `network/mirror_cache.py`, `network/mirror_metadata.py`, `network/mirror_policy.py`, `network/mirror_settings.py`, `setup/mirrors.py`, `setup/mirror-catalog/al2023.json`, `setup/mirror-catalog/rocky9.json`, `tests/test_dependency_mirror.py`, and `tests/test_mirror_profiles.py`.
  - **No removals**; `claude-container.ps1` and `.gitattributes` already match `sandbox-ref-37` byte-for-byte.
  - **Update manifest and current-state references:** move `tests/test_reference_copy.py` to `sandbox-ref-37` (`be3756828e78aef03770ad8ad9d273051bfe2311`), rewrite 1 reference in `README.md`, and rewrite 2 references in `docs/network-contract.md` (keeping 12 historical references).
- **Update Claude's runtime build context.**
  - Add `network/revisions.py` to `Containerfile` `COPY` beside `network/relay.py` and `network/mux.py` so `/opt/sandbox-egress/mux.py` and `relay.py` resolve their local imports inside the built runtime image.
  - Add `!network/revisions.py` to `.containerignore`.
- **Align Claude's per-agent tests with `sandbox-ref-37`.**
  - `tests/test_image_pins.py`: add `BuildContextTests` validating `Containerfile`, `.containerignore`, `network/Containerfile`, `network/.containerignore`, `launcher/engine/`, and copied local Python imports.
  - `tests/test_runtime.py`: include `network/revisions.py` in `test_build_context_excludes_sensitive_and_unrelated_files`.
  - `tests/test_network_runtime.py`: copy `setup/mirrors.py` and `setup/mirror-catalog/` into the fixture installation in `setUp()`, and update `test_readiness_binds_policy_guard_and_protocol` to mutate `mux=2` → `mux=1` for `MUX_PROTOCOL = 2`.
  - `tests/test_setup_runtime.py`: update the guard revision assertion to `abi3-seccomp-mux-v2`, update the historical-proxy mutation to strip ` tls={ENFORCEMENT}` from the updated `network/proxy.py` readiness format (and assert the mutation changed the source), and keep `answers()` accurate for `mirror` mode.
  - `tests/test_setup_wrapper.py`: update `answers()`, extend `test_managed_real_wrapper_admits_saved_modes_and_preserves_network_overrides` with saved `mirror` mode (treating empty override over saved `mirror` as selecting Claude's `provider` default requiring setup), and update the invalid-mode error assertion to `must be offline, mirror, provider, or unrestricted`.
- **Update Claude's documentation and parity record.**
  - Update `README.md` (network modes table, `mirror` mode and `/mirror/` in `provider` mode, `--container-mirror`, residual request visibility disclosure, and Windows Podman machine notes), `docs/setup.md` (dependency mirror setup, catalog, `.sandbox-mirrors.json`, and client settings for DNF/Maven/PyPI/npm/Cargo/Go), `AGENTS.md` (current `mirror` mode and protocol revision notes), `docs/network-contract.md` (add the Dependency mirror contract section, copy the reference row from `sandbox-container`, and update Claude's parity row), and `docs/validation.md` (record `sandbox-ref-37` adoption results in the working session and pending post-closure runs).
- **Keep reference-only assets out of `claude-container`.** `tools/mirror-validate.sh`, `tools/mirror-validate.ps1`, `tests/test_mirror_validate.py`, `tools/propagate.py`, `tools/adoption-run.sh`, and reference-only specs (`mirror-validation`, `reference-propagation`, `adoption-runner`, `change-validation`) remain in `sandbox-container`.

## Capabilities

### New Capabilities

- `dependency-mirror`: Operator-managed read-only dependency mirror library (`--container-mirror`), launch-time profile selection, read-only route and verified HTTPS upstream enforcement, bounded cache, and RPM/Maven/PyPI/npm/Cargo/Go client support, including Windows drive profile imports and host Python 3.9+ verification.

### Modified Capabilities

- `container-launcher`: Admit explicit `CLAUDE_CONTAINER_NETWORK=mirror` (requiring protected installation, runtime directory, proxy image, and qualification without provider policy/auth), require current local qualification for `mirror` alongside `offline` and `provider`, and name `offline, mirror, provider, or unrestricted` on invalid mode.
- `container-setup`: Offer explicit `mirror` networking with its request-visibility notice, skip authentication assistance in `mirror` mode, prepare immutable egress service + protected mirror catalog for `mirror` and `provider`, bypass saved worktree scope for `--container-mirror`, treat empty `CLAUDE_CONTAINER_NETWORK` over saved `mirror` as Claude's `provider` default, and require self-contained image build contexts with `network/.containerignore` cache invalidation.
- `network-egress`: Accept `CLAUDE_CONTAINER_NETWORK=offline|mirror|provider|unrestricted` while keeping Claude's `provider` default, carry concurrent CONNECT and mirror streams over multiplex protocol v2 (`GUARD_REVISION` v2) with reserved provider capacity, allow mirror-only streams without CONNECT in `mirror` mode, add mirror boundary qualification and mirror LAN scope exceptions, report active mirror profiles at startup, and disclose mirror request path/timing visibility.
- `session-container-engine`: Extend the session network boundary rule to `mirror` sessions and to `provider` sessions with active mirror upstreams, allowing nested containers and builds with `--network=host` to reach the confined loopback mirror while `--network=none` cannot.
- `toolchain-library`: Allow schema 2 toolchain recipes (including image-only toolchains) to declare optional bounded `registries` mirror profile names without authority to define upstreams or select network mode.
- `windows-launcher`: Support `mirror` mode and `--container-mirror` through `claude-container.ps1`, accept saved `mirror` preferences in the bootstrap, and update `provider` session behavior to include active dependency mirror routes alongside CONNECT.

## Impact

- **Shared files:** 33 modified and 10 added under `launcher/`, `network/`, `setup/`, and `tests/`, copied byte-for-byte from `sandbox-container` tag `sandbox-ref-37` (`be37568`). Any shared defect pauses adoption for a fix in `sandbox-container`.
- **Claude-specific files:** `Containerfile`, `.containerignore`, `tests/test_reference_copy.py`, `tests/test_image_pins.py`, `tests/test_runtime.py`, `tests/test_network_runtime.py`, `tests/test_setup_runtime.py`, `tests/test_setup_wrapper.py`, `README.md`, `AGENTS.md`, `docs/setup.md`, `docs/network-contract.md`, `docs/validation.md`, and `openspec/specs/`.
- **Operators:** Updating to `sandbox-ref-37` changes `Containerfile`, `network/Containerfile`, `network/guard.c`, `network/mux.py` (`MUX_PROTOCOL` v2), and `GUARD_REVISION` (`abi3-seccomp-mux-v2`). Operators must rerun `claude-container --container-setup` (or `.\claude-container.ps1 --container-setup` on Windows) with image refresh enabled so the runtime image, egress proxy image, guard binary, and qualification reports rebuild to matching revisions.
- **Validation boundary:** In-session checks verify manifest identity, alignment, build-context rules, static checks, and non-runtime unit suites (including host Python 3.11.2, `docgen:1.0.0` Python 3.12.3, and Rocky 9 `c7307cfbcff9` Python 3.9.25). Real-engine `tests/run-runtime.sh`, `tools/adoption-run.sh`, `tools/mirror-validate.{sh,ps1}`, and Windows PowerShell 5.1 validation run as post-closure follow-up on WSL, Rocky Linux 9, and Windows hosts.
