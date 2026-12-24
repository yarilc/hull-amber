# Network policy contract

## Remote inference and data confidentiality

Remote inference sends prompts and selected context, which may include workspace data,
to the chosen provider. Hull limits provider connections to the hosts in the selected
profile. The request content and the provider account used within the end-to-end TLS
connection are outside that filter's scope.

Offline and mirror modes cannot reach a hosted model. Keeping inference inputs on
the machine requires a compatible harness and a locally available model.

## Dependency mirror

Explicit `mirror` mode serves operator-approved read-only dependencies through
`http://127.0.0.1:18081/mirror/`. The trusted service opens verified HTTPS
connections to the configured repositories. Approved upstreams can see the
requested paths, allowed read headers and timing. Provider mode also offers
this endpoint alongside its end-to-end CONNECT tunnels (carrying both stream
types over multiplex protocol v2 with reserved provider capacity). Offline mode
starts without either channel.

A nested container or build step uses `--network=host` to join the session
engine's network namespace and reach the confined listener; `--network=none`
cannot reach it. The private profile library uses
`~/.local/share/hull-mirrors` on native Linux and
`<host_root>/shared/mirrors` with the managed macOS or Windows entry. The
library and upstream trust inputs stay outside agent-writable mounts.

Status: mandatory implementation/acceptance complete; specifications synchronized
and change archived as `2026-11-07-add-enforced-network-egress` following
the IPC design revision. IP-only tests passed, but an unapproved workspace Unix
socket bypassed that candidate, now replaced by mandatory native confinement.
The ABI-3 guard and multiplexed proxy are integrated; evidence and remaining
authenticated compatibility gaps are recorded separately.
See [the validation record](validation.md). A real account request using existing
OAuth credentials, fresh isolated login, saved-credential reuse and automatic
refresh after expiry passed in operator-reported checks. Real-key API access
remains unverified.
API-key support remains implemented with mandatory synthetic coverage; the
separately authorized real-key check is optional and unavailable without a key,
and does not block this change or account use. It is not counted as a passed
real-provider test.

The durable contract is [network-egress](../openspec/specs/network-egress/spec.md).
The [archived change](../openspec/changes/archive/2026-11-07-add-enforced-network-egress/)
retains the design, delta specifications, completed tasks and optional real-key
API check.

## Portable behavior

| Mode | Agent access | Session container engine (library images) |
| --- | --- | --- |
| unset/empty effective mode | `provider` (Claude's default); setup guidance without a protected installation or the saved provider settings | As `provider` |
| `offline` | Own loopback, pipes and fixed-peer socket pairs only | No external path; library images only |
| `mirror` | Loopback/pipes/pairs and preconnected read-only dependency mirror (`http://127.0.0.1:18081/mirror/`); no provider CONNECT | Session loopback dependency mirror only (`--network=host`); library images only |
| `provider` | Loopback/pipes/pairs and preconnected exact-destination CONNECT proxy plus read-only dependency mirror | Session CONNECT proxy policy and dependency mirror; library images only |
| `unrestricted` (explicit only) | Ordinary runtime networking | The session's network; may also pull |

Host Podman delegation was removed in every mode: an exact `HULL_AMBER_PODMAN=1`
stops the launch with migration guidance. The engine shares the session's
network namespace, so its containers inherit the boundary of the mode.

New users must first run `bash ./hull-amber.sh --hull-setup`, then
use its managed launcher, which supplies validated saved preferences. Explicit
operator modes remain supported for manual installations and maintenance.
A missing or empty mode selects `provider`; without the saved provider settings
it stops with setup guidance before engine queries and state creation, and a
managed empty override never restores the saved mode. No working-directory
configuration is discovered. Offline sessions cannot reach the Claude API.
Provider sessions forward `ANTHROPIC_API_KEY` by name only with the
`anthropic-api` profile. Managed restricted launches run the fixed qualification
gate when current evidence is absent. Standalone `--hull-qualify` uses the
same default mode and fixed protected controls. Maintenance consent is separate
from mode selection.

Unknown modes fail before image operations. Restricted setup errors never retry
with unrestricted networking. Operator configuration selects the outer policy;
workspace/application settings, native approvals, YOLO, and shell mode cannot
broaden it. Restricted agents have no direct route, external resolver, UDP/QUIC,
host/LAN/metadata access, lateral session access, or proxy administration access.

## Required kernel and IPC boundary

Restricted agent and session proxy containers drop all capabilities and enable
container-level no-new-privileges before code executes. Caller identity,
keep-id user namespaces, standard OCI seccomp, host security policy and mount
restrictions remain unchanged. Hardening rejection stops preparation without
adding privileges or retrying with unrestricted networking. Explicit
unrestricted launches receive the same agent capability drop, no-new-privileges
and resource budgets, but no egress proxy, guard or network restriction.
Agent memory, CPU and process budgets, the set of budgets actually enforced and
the optional lifetime are part of the qualification identity. A managed launch
qualifies the effective settings when its existing report fails to match.

Every session proxy has budgets of 128 processes and 256 MiB memory, enforced
for each controller (`pids`, `memory`) the rootless engine delegates; a budget
whose controller is not delegated is not requested and is announced. Provider
startup verifies configured and effective cgroup v2 limits plus actual proxy
hardening before agent execution: an enforced limit must be exact and an
unenforced one absent. An unknown cgroup layout, an unverifiable controller list
or an ignored delegated limit blocks preparation. Proxy failure or exhaustion
leaves outbound access closed and retains bounded owned cleanup and primary
application/signal status. Per-session budgets do not replace multiplex/TLS
inspection bounds.

Both restricted modes require a protected static native bootstrap before any
application, interpreter, relay or shell initialization. Native Linux and WSL2
x86_64 require usable Landlock ABI >= 3, rootless same-host Unix Netavark/Podman
>= 4.9, standard OCI seccomp and the complete local qualification gate. Exact
kernel/server pins and upper version bounds do not determine admission. The
previous WSL 6.6.87.2 / server 4.9.3 results remain measured evidence. SELinux and
AppArmor may stay enabled without guaranteed compatibility; policy failures stop
startup without weakening them. An ABI query or mock pass alone is insufficient.

The bootstrap sets no_new_privs, installs ABI-3 MAKE_SOCK/REFER filesystem rules,
and stacks a restrictive native x86_64 seccomp filter on the standard OCI profile.
SELinux, noexec tmpfs and ordinary rootless privileges remain unchanged. Deny new
socket families except IPv4/IPv6 (contained by private network=none), including
Unix, VSOCK and Netlink. Permit only connected AF_UNIX stream/seqpacket pairs;
deny retargetable datagram/raw pairs, compat/x32 syscall ABIs, io_uring operations
and pidfd_getfd. A failed rule/filter installation stops before agent code.
Never replace/weaken the OCI profile or retry unrestricted automatically.
The bootstrap also rejects every nested mount below the private `/tmp`, `/run`
and `/var/tmp` roots, except the engine's `/run/.containerenv` file, the
provider's verified `/run/hull-egress`, and `/run/secrets` only as a
read-only tmpfs. The wrapper, proxy and qualification gate mount that empty read-only tmpfs at
`/run/secrets` so engine default mounts there (RHEL `mounts.conf` subscription
secrets) are skipped; a writable `/run/secrets` still stops startup.

Provider mode retains exactly one bootstrap-verified preconnected data channel
to its protected session proxy; offline retains none. A versioned bounded
multiplex protocol supports repeated/concurrent independently authorized tunnels.
The relay is confined, no unfiltered supervisor remains, and neither proxy nor
protocol sends host descriptors or exposes administration. Channel death fails
closed and requires a new session; no finite one-shot socket pool or reconnect
exception is permitted. Close the data FD before executing the application branch.
An established channel does not expire merely because no frames arrive: an idle
prompt needs no heartbeat or reconnect. After the first frame byte, header and
payload completion share an absolute 10-second deadline. Stream idle operations
remain bounded at 300 seconds and tunnel lifetimes at 12 hours; ordinary tunnel
expiry and missing close acknowledgement preserve a healthy session channel.
The caller waits at most ten seconds for acknowledgement after CLOSE transmission;
compact closing records occupy the existing 64-stream budget until remote CLOSE.
Exhaustion refuses new local opens while existing healthy tunnels continue. Late
frames retain state/credit checks; discarded DATA receives no new credit. A
64-entry control queue, one sender and at most 64 shared stream-close tasks bound
closure work. Temporary queue saturation applies bounded backpressure outside
stream locks; queue admission, writer-lock acquisition and drain share an
absolute 30-second control-write budget. Sustained write failure closes the
channel; recoverable congestion alone does not. EOF, incomplete
frames, protocol errors and actual proxy loss continue to fail closed.

External pathname/abstract Unix services stay inaccessible regardless of mount,
alias, socket type or creation time. **New named Unix services and unconnected Unix sockets are denied everywhere,
including private tmpfs.** Existing connected pairs may have inert private names,
but cannot become listeners, retarget or publish on host binds. Preserve own-loopback services, pipes and
fixed-peer connected stream/seqpacket pairs. Verify attempts to retarget those
pairs, descriptor transfer and inheritance against controlled external peers.
Host agents, named caches/daemons and external supervisors are incompatible with
restricted mode; a private runtime directory does not restore named IPC.

Landlock additionally denies socket inode creation/placement on shared file
state. Verify private /tmp, /run and /var/tmp roots and reject overlapping binds;
explicit REFER grants retain baseline ordinary rename/link/Git/worktree behavior.
Keep HOME/configuration unchanged and use a private 0700 XDG_RUNTIME_DIR for
ordinary runtime files. Preserve validated terminal/pipe/file stdio and close all
other inherited handles before preparation. Explicitly use private PID/IPC
namespaces; expose no host process, namespace, ring or device handles.

The release matrix records kernel/architecture, ABI, bootstrap/filter/protocol
identities, engine/backend, standard OCI policy, filesystem and actual positive/
negative results. Test Unix bypasses, alternate-family denial with positive
controls, async/compat syscalls, actual tool execution and session lifecycle.
Historical IP-only passes and mocked guard passes remain component evidence.
Startup requires current protected installation qualification plus mandatory
per-session checks. Qualification uses controlled positive/negative IP/IPC,
alternate-transport and provider TLS evidence in the actual production path;
an unavailable required control is blocking. Reports bind the actual host/boot,
engine/backend/security artifacts, code, immutable images, selected policy/profile,
CA trust, hardening and the engine host's IPv6 state. On kernels booted without
IPv6, kernel rejection of `AF_INET6` replaces the IPv6 positive control; any
contradictory evidence blocks. Changed inputs invalidate reuse; unobservable active LSM
policy identity causes a fresh gate each launch. Local qualification does not
claim exhaustive platform acceptance. Authenticated
account login/reuse/refresh has scoped manual evidence; optional real-key API
readiness remains unverified. Actual tool execution has a separate synthetic
Messages-API check.

These semantics are the common contract. Each sibling wrapper needs its own
bootstrap integration, compatibility and enforcement evidence before adoption
can be declared complete. Kernel/API references are recorded in the change's
design; this document does not claim that the current environment passed them.

Provider policies are versioned protected inputs outside writable mounts. They
select exact normalized hostnames and ports, normally HTTPS CONNECT on 443.
Connection-time IPv4/IPv6 validation denies private/special destinations and DNS
rebinding. Explicit local exceptions require an exact destination, address scope,
and port. Denials never add exceptions. TLS verification remains enabled without
decryption. Shell/commands that ignore proxy variables remain isolated.

API and account authentication use separate profiles. SSO, cloud/gateway/local
providers, optional features, Git, registries, browsing, and MCP destinations
require explicit reviewed additions. Record policy revision, source date, CLI
version, authentication method, and actual compatibility evidence. Disable
unnecessary optional traffic using version-supported controls.

Image pulls, proxy acquisition, and build RUN steps are separate host maintenance
activities. Exact operator maintenance authorization is required for acquisition
or builds; selecting unrestricted runtime mode does not authorize maintenance.
The runtime filter does not constrain those host activities. Do not forward
maintenance authority into the agent.

Each session owns distinct recoverable resources. Setup failure and shutdown
remove only owned resources within one 20-second budget and preserve the primary
exit/signal status. Proxy failure leaves outbound connections closed. Protected
bounded logs contain sanitized destination/port/reason, never secrets or payloads.

## Session container engine

A session whose toolchain library holds images gets a private container engine
(`session-container-engine`). It does not open a path around the boundary:

- **Network:** the engine owns the session's network namespace, created with the
  session's own network options (`--network=none` in offline and provider mode),
  and the session joins it. Nested containers, with their own namespace or with
  `--network=host`, have no route, DNS or connection that the session lacks; the
  engine pulls nothing in restricted modes.
- **Guard:** nested containers do not run under the in-process guard. Their reach
  is bounded by construction: the session's network namespace, and engine mounts
  limited to the workspace, the library's read-only image store and the CA
  bundle when trusted. No Podman socket, state, configuration or credential is
  mounted, and `/run/secrets` is masked.
- **Qualification:** restricted qualification adds the `session-engine` check. A
  probe engine configured like a session's must show its documented hardening
  (bounding set `cap_setuid,cap_setgid,cap_sys_chroot`, no-new-privileges, the derived seccomp
  profile, the keep-id mapping, the TUN device and no FUSE device) and a read-only store;
  a nested container started with `--network=host` must see its own procfs and
  host name, no secrets, no route and no TCP path out. The report binds the engine
  image ID and the seccomp profile digest, and a launch that starts an engine runs
  `qualify.py check --engine`, which refuses an installation without them.

| Check | Tests |
| --- | --- |
| No path out of an offline session | `hull-core`'s `tests/test_network_runtime.py::test_offline_session_engine_has_no_external_path` (`docs/launcher-test-map.md` there); the `session-engine` probe (`tests/test_qualification.py::test_engine_case_checks_hardening_views_and_reach`, `run-runtime.sh --qualification`) |
| Private views, no secrets, read-only store | `tests/test_runtime.py::SessionEngineTests`; the `session-engine` probe |
| Hardening exceptions | `tests/test_engine.py::EngineOptionsTests`; the `session-engine` probe |
| Qualification binding | `tests/test_qualification.py::test_engine_identity_requires_the_engine_checks`, `test_engine_launch_requires_a_qualified_engine` |

## Claude migration examples

Managed installations use the command printed by setup and qualify the
current boot and effective settings as needed. The examples below use a
manually prepared, protected installation. Use the installed wrapper path in
place of `./hull-amber.sh` when the checkout is agent-writable.

```bash
# Qualify the offline mode without model requests.
HULL_AMBER_NETWORK=offline ./hull-amber.sh --hull-qualify

# Offline shell with the prepared runtime image.
HULL_AMBER_NETWORK=offline ./hull-amber.sh --hull-shell

# Restricted API session with an operator-installed policy.
HULL_AMBER_NETWORK=provider \
HULL_AMBER_NETWORK_PROFILE=anthropic-api \
HULL_AMBER_NETWORK_POLICY="$HOME/.local/lib/hull-amber/current/agent/policies/default.json" \
HULL_AMBER_NETWORK_RUNTIME_DIR="$HOME/.local/state/hull-amber-egress" \
HULL_AMBER_EGRESS_IMAGE="$egress_image" \
./hull-amber.sh

# Select anthropic-account (api.anthropic.com, platform.claude.com) for account login/reuse/refresh.
# Prepare service/image/runtime per README; see validation.md for evidence limits.
# Explicit broad-network compatibility.
HULL_AMBER_NETWORK=unrestricted ./hull-amber.sh

# Operator-controlled preparation; runtime mode does not filter build traffic.
HULL_AMBER_NETWORK=unrestricted HULL_AMBER_MAINTENANCE=1 \
./hull-amber.sh --hull-build
```

Changing profiles or adding endpoints requires an operator policy revision and
revalidation. An agent-writable launcher cannot protect its own future launches;
install launcher/helpers/policies outside every writable workspace/state tree.

## Five-wrapper parity checklist

The reference is `hull-core`; the five wrappers are Claude (this
repository), Codex, Antigravity, OpenCode and Pi. Ports copy `network/`, `setup/` and the shared tests unchanged. Each
wrapper keeps the following per-agent items:
- its own `agent/profile.json` (variable prefix, images, labels, native home,
  command, configuration variable, authentication methods and their required
  hosts, and optional `install.files`: extra agent files, such as a version
  pin, that setup installs next to the wrapper and that qualification binds,
  and optional `install.runtime_build`: `wrapper` makes setup build the runtime
  image with the installed wrapper's build-only `--hull-build`; an
  account method's `login_args` may be empty when the agent has no login
  command, and setup then offers sign-in inside the interactive agent; and
  optional `native.protected_env`: the variables and `_`-terminated prefixes
  the agent itself reads, which toolchains cannot set; Claude lists
  `CLAUDE_CODE_`, `ANTHROPIC_`, `DISABLE_TELEMETRY`, `DISABLE_AUTOUPDATER`,
  `DISABLE_ERROR_REPORTING` and `ENABLE_CLAUDEAI_MCP_SERVERS`);
- its own provider policies in `agent/policies/`;
- its wrapper and agent image.

`tests/test_alignment.py` fails if an agent identifier enters the shared files.
Variable prefixes differ; behavior and migration semantics must agree.

Port checklist for a wrapper:
1. Copy `network/`, `setup/` and the shared tests listed in `tests/test_alignment.py`.
2. Write `agent/profile.json` and `agent/policies/default.json`.
3. In the wrapper, keep CLI, engine verification, image operations, state layout
   and the agent container lifecycle. Call `network/session.py` `prepare`,
   `start`, `agent-args` and `stop` as documented in `network/README.md`. Add
   only agent-specific command, environment and credential options.
4. Pass the remaining shutdown budget to `stop`, and terminate an in-flight
   `start` by process group.
5. Adapt the agent-specific tests, then run the shared and runtime suites.

Later shared changes reach the wrappers through a new `hull-ref-N` tag of
`hull-core` and its `tools/propagate.py`; see `docs/propagation.md`
in `hull-core`.

| Wrapper | Contract adoption | Implementation | Real enforcement | Auth compatibility |
| --- | --- | --- | --- | --- |
| Hull core (reference) | Reference (`hull-ref-23`, shared launcher core) | Guard, qualification, read-only dependency mirror (`mirror` mode) and guided setup integrated; session container engine for image toolchains, with systemd in nested containers, host Podman delegation removed; Windows entry on a Podman machine (WSL provider) with installer, offline, mirror and unrestricted modes; no provider mode (no authentication method); provider mechanics and the shared provider lifecycle covered by the fixture profile, with provider sessions through the fixture agent's own launcher and gate. macOS entry for rootless Podman Machine on Apple Silicon with a native aarch64 guard; bundled toolchain and mirror catalogs removed in favor of standalone toolchain repositories; templated concise README and six focused user guides rendered from `docs/templates/` Agent profiles can opt into choosing the provider during basic setup. | WSL ABI 3: all runner modes passed (2026-11-22); `sandbox-ref-29` to `sandbox-ref-31` runner modes in a nested `cgroupfs` engine passed except the recorded budget and explicit-limit tests, `sandbox-ref-32` and `sandbox-ref-33` modes from a session passed except the nested-engine cases, `sandbox-ref-34` all modes from a session passed except the nested-engine cases and the tests that need cgroup limits, and its engine case passed on the machine's engine (2026-11-24), `sandbox-ref-35` all modes passed natively, the terminal tests included (2026-11-25), `sandbox-ref-36` the unit discovery, default, network, qualification, setup and setup runtime modes passed natively, the terminal tests included, and the engine started without a capability error (2026-11-26), `sandbox-ref-37` working-session unit discovery, host unit suites and Python 3.9.25 host-module sweep passed with runner modes unavailable in the session (2026-11-29, native WSL follow-up pending), `sandbox-ref-38` working-session unit discovery, host unit suites and Python 3.9.25 19-module sweep passed with runner modes unavailable in the session (2026-11-30, native WSL follow-up pending); Podman machine on Windows: validation script passed on both PowerShell editions (2026-11-21) and on 5.1 with the session engine (2026-11-24), nested systemd: runtime and qualification modes passed on the machine's engine (2026-11-26), `sandbox-ref-37` pre-fix (`3d6f264`) mirror setup/verify/live/nested-systemd/DNF/offline checks and PowerShell 7 validation script passed (2026-11-28, PowerShell 5.1 follow-up pending), `sandbox-ref-38` (`c140b41`) `--container-install` refresh in `mirror` mode, `go-public` (`sumdb` `https://sum.golang.org/`, narrow `module_prefixes`) `--container-mirror add`/`verify`, live `go get github.com/google/uuid` (`v1.6.0`) with `GOSUMDB=sum.golang.org` intact and unapproved `go get github.com/pkg/errors` (`403 Forbidden`) passed (2026-11-30, `tools/mirror-validate.ps1` on PowerShell 5.1 and 7 follow-up pending); native Linux (Rocky 9, Podman 5.8.0, `systemd` with `memory` and `pids`, no IPv6): `sandbox-ref-34` engine budgets and offline engine sessions verified, `sandbox-ref-35` every mode passed with the guarded terminal tests unavailable, and a terminal attached in an interactive session (2026-11-25), `sandbox-ref-36` the same modes as on WSL passed with the guarded terminal tests unavailable, and an unrestricted session started its engine without a capability error (2026-11-26), `sandbox-ref-37` pre-fix (`3d6f264`) mirror setup/live/nested-systemd/DNF/offline checks, `--qualification`, `--network`, `--setup-runtime`, `--guard`, default runtime, `shellcheck.sh` and `powershell.sh` passed and post-tag (`be37568`) `shellcheck.sh`, `powershell.sh` and `mirror-validate.sh` (`22/0/0`) passed (2026-11-29 to 2026-11-30, `sandbox-ref-38` runner and validator rerun pending). For `sandbox-ref-39`, working-session launcher, setup, network and toolchain suites passed. For `sandbox-ref-41`, working-session qualification, session, launcher, setup and alignment suites passed with SELinux disabled, and on Apple Silicon with SELinux `Enforcing` offline setup passed peer readiness and the TCP/UDP controls but failed the Unix positive controls (2026-12-01). For `sandbox-ref-42`, working-session qualification, session, launcher, setup and alignment suites and a real Podman Unix fixture smoke passed with SELinux disabled, and on Apple Silicon with SELinux `Enforcing` offline setup passed the Unix positive controls but the guarded probe failed on an x86_64 syscall number (2026-12-01). For `sandbox-ref-43`, working-session qualification, session, launcher, setup and alignment suites passed with SELinux disabled, and on Apple Silicon with SELinux `Enforcing` offline setup passed qualification but the smoke session crashed on a `map` denial for the installed guard (2026-12-01). For `sandbox-ref-44`, working-session qualification, session, launcher, setup, toolchain and alignment suites, ShellCheck and a real Podman smoke with staged `ro,Z` copies passed with SELinux disabled, and on Apple Silicon with SELinux `Enforcing` offline setup with labels, a session writing its configuration and an added `node24` toolchain passed, while the refusal after `restorecon -F` named the guest release path as its setup step (2026-12-01). For `sandbox-ref-45`, working-session launcher, wrapper, macOS launcher and alignment suites and ShellCheck passed, and on Apple Silicon with SELinux `Enforcing` the refusal after `restorecon -F` named the Mac setup step, while mirror setup failed on a proxy `read` denial in the unlabeled session directory (2026-12-01). For `sandbox-ref-46`, working-session launcher, wrapper, macOS launcher, qualification, setup, session, toolchain and alignment suites and ShellCheck passed, and on Apple Silicon with SELinux `Enforcing` mirror setup, an approved npm mirror read with `403` controls and a blocked direct request, and a session with an image toolchain and its container engine passed (2026-12-01). For `sandbox-ref-47`, working-session macOS launcher, setup, launcher, wrapper and alignment suites and ShellCheck passed, and on Apple Silicon with SELinux `Enforcing` the managed macOS command installation, session launch from a moved checkout, refusal of an unrelated command file, and `current` update passed (2026-12-01). For `sandbox-ref-48`, working-session toolchain, launcher, wrapper, setup, engine, session, qualification, macOS launcher, mirror, propagation, image-pin and alignment suites, Rocky 9 Python 3.9.25 checks and ShellCheck passed with SELinux disabled (2026-12-01). For `sandbox-ref-49`, working-session toolchain, mirror, launcher, wrapper, setup, validator, propagation, alignment and full Docgen Python 3.12 / host Python 3.11.2 (with real npm and Git) / Rocky 9 Python 3.9.25 suites and ShellCheck 0.11.0 passed with bundled catalogs removed (2026-12-02). For `sandbox-ref-50`, working-session `test_render_docs` (7/7), `test_propagate` + `test_adoption_run` (40/40), host `test_alignment`/`test_image_pins`/`test_agent_profile` (55 passed, 3 skipped), Docgen Python 3.12 suite (359 passed, 1 skipped), Rocky 9 Python 3.9.25 suite (228/228), and ShellCheck 0.11.0 passed with templated user docs rendered across reference and sibling previews (2026-12-02); `tools/powershell.sh`, native WSL/Linux runner modes, `tools/mirror-validate.{sh,ps1}`, Windows PowerShell 5.1/7 validation and Apple Silicon `libkrun` SELinux `Enforcing` follow-up are pending. For `sandbox-ref-52`, the working-session unit discovery, serially and through the new parallel runner, and the launcher, wrapper, setup and runner suites on Docgen Python 3.12 and Rocky 9 Python 3.9.25 passed with test code changes only, the serial launcher tests taking 374 s instead of 763 s (2026-12-02); native WSL/Linux `--wrapper` and `--setup` follow-up pending. For `sandbox-ref-53`, the working-session `--network` mode, with provider sessions through the fixture agent's launcher and gate and the shared lifecycle cases, passed except the `cgroupfs` budget and resource-exhaustion cases, and `--qualification` passed after the runtime installations gained `launcher/macos/guest.py` (2026-12-02); native WSL/Linux serial runs pending For `sandbox-ref-56`, operator smoke passed on Apple Silicon and Windows 11. For `sandbox-ref-57`, the Apple Silicon operator smoke passed with host CA import enabled, and all three new CA staging regression cases passed in the working session. For `sandbox-ref-58`, the Apple Silicon operator measured an engine limit of 2 CPUs, 4 GiB and 921 tasks. Native Linux and WSL release runs are pending. See [validation](https://github.com/yarilc/sandbox-container/blob/main/docs/validation.md#release-sandbox-ref-58-2026-12-05). For `sandbox-ref-59`, the full working-session unit discovery matched the previous tag on every common test method, and six new provider tests passed. Image-dependent runner modes are pending. See [validation](https://github.com/yarilc/hull-core/blob/2beb1b8dea5d1b20df627b4dae1bd6d223904ce3/docs/validation.md#release-sandbox-ref-59-2026-12-05). `hull-ref-1` (2026-12-05, the family rename): the unit suite matched `main` apart from two updated checklist expectations, and Python 3.9 compilation and the static checks passed in the working session. ShellCheck, PowerShell and every runner mode were unavailable there and are pending on WSL and the native Linux host. See the [validation record](https://github.com/yarilc/hull-core/blob/main/docs/validation.md#release-hull-ref-1-2026-12-05). For `hull-ref-15`, the targeted working-session checks passed and native runner checks are pending. See the [reference validation](https://github.com/yarilc/hull-core/blob/c16ab0d4b013739314ed63e83b72dedc8f7f7211/docs/validation.md#release-hull-ref-15-2026-12-10). For `hull-ref-17`, the full working-session unit suite matched the `hull-ref-16` baseline with three new `test_setup` tests passing, Python 3.9.25 compilation and the packaging dry-run passed, and real Podman 6.2.0 operator checks verified per-wrapper `io.hull.product` image IDs and `test_qualification` (55/55); native WSL and Linux `--full` runs are pending. See the [reference validation](https://github.com/yarilc/hull-core/blob/6d60f4a00e3019c4aaf42402f7404573306268f3/docs/validation.md#release-hull-ref-17-2026-12-14). For `hull-ref-18`, the full working-session unit suite matched the `hull-ref-17` baseline apart from two new session-limited cases that pass in Docgen; Python 3.9.25 compilation, the PowerShell checks and the packaging dry-run passed; and the tag moved to `93259e4` before push, after the `hull-opal` adoption found a shared alignment test defect. Native WSL and Linux `--full` runs are pending. See the [reference validation](https://github.com/yarilc/hull-core/blob/93259e4095c57536d51be6c6b385d43907f9dd48/docs/validation.md#release-hull-ref-18-2026-12-15). For `hull-ref-20`, every failure of the full working-session unit suite also fails on the `hull-ref-19` baseline; Python 3.9.25 compilation, the PowerShell checks and the packaging dry-run passed, and both rewritten guard tests passed with the guard built on Alpine 3.25.1. Native WSL and Linux `--full` runs are pending. See the [reference validation](https://github.com/yarilc/hull-core/blob/1c2859840711160633d319274258df359e025ba0/docs/validation.md#release-hull-ref-20-2026-12-19). For `hull-ref-23`, the full working-session unit suite matched the `main` baseline with zero regressions, Python 3.9.25 compilation, PowerShell checks and the six wrapper dry runs passed, and all six wrappers adopted the tag. Host runner checks are pending. See the [reference validation](https://github.com/yarilc/hull-core/blob/b9ec8a27b70bf455a633b19f6da928484fff8e1b/docs/validation.md#tag-hull-ref-23-2026-12-24). | Not applicable |
| Claude | Adopted `hull-ref-23`: shared launcher core | Shared launcher core, mandatory bootstrap, multiplexed proxy (v2), read-only dependency mirror (`mirror` mode and `/mirror/` in `provider` mode) and guided setup integrated; session container engine for image toolchains, with systemd in nested containers, host Podman delegation removed; Windows entry on a Podman machine (WSL provider) with installer and every network mode | WSL ABI 3: all runner modes passed on `sandbox-ref-28` (2026-11-22); `sandbox-ref-34` modes from a Claude session with its engine passed except the nested-engine cases and the tests that need cgroup limits, and the engine and setup runtime cases passed on the machine's engine (2026-11-25), `sandbox-ref-35` unit discovery, guard, network, feasibility and setup runtime modes passed natively, the terminal tests included, with the interrupted-creation case passing alone after timeouts in the full network run (2026-11-25), and `sandbox-ref-36` unit tests of the changed files, setup, setup runtime, qualification and wrapper modes and the engine cases of the runtime and network suites passed natively, the other modes not rerun (2026-11-26); Podman machine on Windows: setup, account login, a Claude session and the validation script on both PowerShell editions passed (2026-11-22), the validation script on 5.1 with the session engine (2026-11-24), and `sandbox-ref-37` (`ec80d88`) targeted PowerShell 7 validation passed including `tools/mirror-validate.ps1` (`24/0/1` with `provider` + `/mirror/` coexistence and nested Rocky 9/AL2023 DNF `gpgcheck=1`) and Claude CONNECT+`/mirror/` and `mirror` env isolation checks (2026-11-30); native Linux (Rocky 9, Podman 5.8.0, `systemd` with `memory` and `pids`, no IPv6): `sandbox-ref-35` unit discovery, guard, network, feasibility and setup runtime modes passed with the guarded terminal tests unavailable, and a terminal attached in an interactive session (2026-11-25); `sandbox-ref-37` working-session suites passed (2026-11-29); `sandbox-ref-38` shared manifest, alignment, build-context checks, host unit suites, full Python 3.12 unit discovery and Python 3.9.25 14-module sweep passed in the working session (2026-11-30), production WSL/Rocky 9 and Windows checks scheduled after closure; `sandbox-ref-54` adoption from a Claude session (2026-12-03): `--wrapper`, `--qualification`, the default mode and `--network` (with Claude Code 2.1.325 against the synthetic Messages API) passed, load failures passing alone; the engine-image cases and setup with the engine qualification unavailable there (no nested engine). For `sandbox-ref-57`, 48 host checks and simulated account and API qualification identities passed. The operator macOS smoke passed. The working-session qualification runner was unavailable because the runtime image was absent. See the [adoption record](https://github.com/yarilc/hull-amber/blob/50a406c41f8af2750abae90c12a596d0f18899fc/docs/validation.md#adoption-of-sandbox-ref-57-2026-12-04). For `sandbox-ref-58`, 47 manifest, alignment and profile tests passed. 11 setup tests passed. The native-architecture synthetic wrapper results matched main. Live runner modes were unavailable in this session. The operator confirmed successful testing. See [validation](https://github.com/yarilc/claude-container/blob/main/docs/validation.md#adoption-of-sandbox-ref-58-2026-12-05). For `hull-ref-1` (2026-12-05, renamed to `hull-amber`), the shared manifest, alignment and profile checks passed and the per-wrapper synthetic suites matched `main` with only the two provider platform failures, also on Rocky Linux 9; live runtime checks were unavailable. See the [validation record](https://github.com/yarilc/hull-amber/blob/main/docs/validation.md#adoption-of-hull-ref-1-2026-12-05). For `hull-ref-15`, the working-session adoption checks passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-amber/blob/141efdf73a3ca5e499ab6cff88e146d6c9ff95cf/docs/validation.md#adoption-of-hull-ref-15-2026-12-10). For `hull-ref-16`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-amber/blob/b3331511e9c81a9204352b629e9642e470ec3184/docs/validation.md#adoption-of-hull-ref-16-2026-12-14). For `hull-ref-17`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-amber/blob/136480460af7545be04003cb7cf8e75b616d3bc1/docs/validation.md#adoption-of-hull-ref-17-2026-12-14). For `hull-ref-18`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-amber/blob/9f83b76fe59170706c8b4b231ffb0c7671f79367/docs/validation.md#adoption-of-hull-ref-18-2026-12-15). For `hull-ref-20`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-amber/blob/cbbdfc2c4def131e3140508f591abe04090bd8b9/docs/validation.md#adoption-of-hull-ref-20-2026-12-19). For `hull-ref-21`, the working-session adoption checks and the packaging dry-run passed, apart from failures and unavailable checks caused by the session. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-amber/blob/c07d58ca4f3e7aa961686eb231afa77a72daa7ef/docs/validation.md#adoption-of-hull-ref-21-2026-12-22). For `hull-ref-22`, the working-session adoption checks and the packaging dry-run passed, apart from failures and unavailable checks caused by the session. Host runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-amber/blob/661c3a0a900b7db5e4432978f118be0892af88b9/docs/validation.md#adoption-of-hull-ref-22-2026-12-23). | Account login, reuse and refresh passed; operator session with tool use passed (2026-11-11, `anthropic-account`); real-key API unavailable; Apple Silicon Mac mini (Podman Machine, aarch64 guard): account login and a chat with Opus 5.5 in provider mode passed (2026-12-03, `sandbox-ref-54`); native Rocky 9 (x86_64 guard): a provider session with the account method answered through the proxy (2026-12-03, `sandbox-ref-54`) |
| Codex | Adopted `hull-ref-23`: shared launcher core | Shared launcher core, guard, multiplexed proxy, qualification, read-only dependency mirror (`mirror` mode, `/mirror/` in provider mode) and guided setup integrated; session container engine for image toolchains, with systemd in nested containers, host Podman delegation removed; Windows entry on a Podman machine (WSL provider) with installer and every network mode | WSL ABI 3: all runner modes passed on `sandbox-ref-28` (2026-11-22), and on `sandbox-ref-36` natively, the terminal tests and the engine cases included, with the shared and wrapper modes passing on a rerun after timing failures under load (2026-11-26); Podman machine on Windows: setup, device-code login, a Codex session, Codex's own sandbox in `unrestricted` and the validation script on both PowerShell editions passed (2026-11-22), the `sandbox-ref-36` smoke test pending (release risk); `sandbox-ref-37` (2026-11-30): unit and static checks in the working session passed; `sandbox-ref-38` (2026-11-30): shared manifest, alignment, build-context checks, host unit suites, full Python 3.12 unit discovery and Python 3.9.25 15-module sweep passed in the working session, runner modes, `tools/mirror-validate` and Windows checks pending after closure; `sandbox-ref-54` adoption from a Codex session (2026-12-03): `--wrapper`, `--qualification`, the default mode and `--network` (with Codex 0.169.0 against the synthetic Responses API) passed, load failures passing alone; the engine-image cases and setup with the engine qualification unavailable there (no nested engine); `sandbox-ref-55` adoption in a restricted `aarch64` session (2026-12-03): shared manifest/alignment/profile host unit checklist, Codex `test_setup_wrapper` (11/11), `docgen:1.0.0` Python 3.12.3 and Rocky Linux 9 Python 3.9.25 non-root unit runs (62 ran, 60 ok, 2 runtime skipped), Python 3.9 `py_compile`, render check and strict OpenSpec validation passed; runner modes, `shellcheck.sh` and `powershell.sh` unavailable offline without prepared images (WSL/Rocky 9 `adoption-run.sh`, Apple Silicon and Windows PowerShell 5.1 follow-ups pending); `sandbox-ref-57` adoption (2026-12-04): 48 host manifest/alignment/profile/installation checks, 12 setup wrapper checks, simulated account/API CA qualification, and Python 3.9 compilation passed. Live runner modes and lints were unavailable in the session. Native Linux, macOS and Windows checks are pending. See [validation](https://github.com/yarilc/hull-jade/blob/ca2c25b1ce8c2e492b7e5e06c09529505368fea6/docs/validation.md#adoption-of-sandbox-ref-57-2026-12-04). For `sandbox-ref-58`, 47 manifest, alignment and profile tests passed. 12 setup tests passed. The native-architecture synthetic wrapper results matched main. Live runner modes were unavailable in this session. The operator confirmed successful testing. See [validation](https://github.com/yarilc/codex-container/blob/main/docs/validation.md#adoption-of-sandbox-ref-58-2026-12-05). For `hull-ref-1` (2026-12-05, renamed to `hull-jade`), the shared manifest, alignment and profile checks passed and the per-wrapper synthetic suites matched `main` with the 13 restricted platform failures, also on Rocky Linux 9; live runtime checks were unavailable. See the [validation record](https://github.com/yarilc/hull-jade/blob/main/docs/validation.md#adoption-of-hull-ref-1-2026-12-05). For `hull-ref-15`, the working-session adoption checks passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-jade/blob/de1af078b87c6e7652406cf7790f7ceafc6b6158/docs/validation.md#adoption-of-hull-ref-15-2026-12-10). For `hull-ref-16`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-jade/blob/bbf9103421750d87e1d97b5ffe0b6a3ebf412c04/docs/validation.md#adoption-of-hull-ref-16-2026-12-14). For `hull-ref-17`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-jade/blob/075ce487ea4ce69e6a17b0075124a3df39c5b981/docs/validation.md#adoption-of-hull-ref-17-2026-12-14). For `hull-ref-18`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-jade/blob/eea1267d280e7aa2246f0b2231070b5b31043534/docs/validation.md#adoption-of-hull-ref-18-2026-12-15). For `hull-ref-20`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-jade/blob/47daace8b5f62fd198051a41fc0326386b94d7d4/docs/validation.md#adoption-of-hull-ref-20-2026-12-19). For `hull-ref-21`, the working-session adoption checks and the packaging dry-run passed, apart from failures and unavailable checks caused by the session. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-jade/blob/842cebe6b75d2eff67ec90c37f571087e1a815ba/docs/validation.md#adoption-of-hull-ref-21-2026-12-22). For `hull-ref-22`, the working-session adoption checks and the packaging dry-run passed, apart from failures and unavailable checks caused by the session. Host runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-jade/blob/02235d62d26a8c43d794460b6606d9b499e0bc25/docs/validation.md#adoption-of-hull-ref-22-2026-12-23). | Operator session with tool use passed (2026-11-11, `openai-account`; 2026-11-22 on Windows); refresh and real-key API checks pending; synthetic Responses API streaming and tool call passed |
| Antigravity | Adopted `hull-ref-23`: shared launcher core | Shared launcher core, native x86_64 and aarch64 guard, qualification, mux v2, operator-managed dependency mirrors alongside provider CONNECT, basic and advanced guided setup, a private engine for image toolchains with nested systemd, and Windows entry. The Apple Silicon entry runs in a Linux Podman Machine guest and requires usable Landlock. The desktop entries manage the dedicated Podman Machine and use host-backed state. Managed restricted launches qualify the current boot when needed. | WSL ABI 3: all runner modes passed on `sandbox-ref-28` (2026-11-23); Podman machine on Windows: setup, Google sign-in, an `agy` session with tool use, token reuse, the Gemini API key method with a dummy key and the validation script on both PowerShell editions passed (2026-11-23); `sandbox-ref-36` shared manifest, migration preflight and local synthetic suites recorded in the validation log, production checks scheduled after closure. `sandbox-ref-37` passed the shared manifest, a real Podman build-context fixture, credential-free wrapper tests and the Python 3.12 and Rocky 9 host-side suites in the working session (2026-11-30). `sandbox-ref-38` passed the shared manifest, alignment and pin suites (36), `test_dependency_mirror` with real npm (27), Python 3.12 unit discovery (644 ran, 551 passed, 91 skipped, 2 git-absent errors) and Rocky 9 Python 3.9.25 host-side suites (365 ran, 357 passed, 8 skipped) in the working session (2026-11-30). Prepared Antigravity runtime and host mirror checks are pending after closure. On `sandbox-ref-54` (2026-12-03), the manifest, alignment, profile, synthetic wrapper, setup wrapper, image pins and fixture inventory passed in the working session. Production runtime and qualification were unavailable because the pinned images could not be prepared. Native WSL/Linux, Windows and Apple Silicon checks are pending. On `sandbox-ref-55` (2026-12-03), the manifest, alignment and profile suites, the Antigravity setup wrapper suite with basic and advanced setup, the adopted setup and macOS launcher suites and the static checks passed in the working session, except checks that fail identically on `main` in that `aarch64` session, where the fake engines report `amd64`. Runner modes, ShellCheck and PSScriptAnalyzer were unavailable. Native WSL/Linux, Windows and Apple Silicon checks, and Google sign-in after basic setup, are pending. On `sandbox-ref-56` (2026-12-04), 62 host checks passed and the existing mirror fixture hit the same Unix socket error on main. Runtime runner modes were unavailable because the images were missing. The macOS operator smoke passed with standard CA trust. Importing the host CAs failed during qualification at `/qualification-ca`. See the [validation report](https://github.com/yarilc/hull-cobalt/blob/5ef63543d91e175a1c01139fa6e93a6d83146a72/docs/validation.md#adoption-of-sandbox-ref-56-2026-12-04). On `sandbox-ref-57` (2026-12-04), 48 host checks and four probe tests passed, along with simulated qualification for both provider profiles. The live qualification runner was unavailable in the session. The macOS rerun with imported host CAs and the native Linux and WSL checks are pending. See [validation](https://github.com/yarilc/hull-cobalt/blob/5ef63543d91e175a1c01139fa6e93a6d83146a72/docs/validation.md#adoption-of-sandbox-ref-57-2026-12-04). For `sandbox-ref-58`, 47 manifest, alignment and profile tests passed. 14 setup tests passed and the mirror case reproduced the Unix socket restriction seen on main. The native-architecture synthetic wrapper results matched main. Live runner modes were unavailable in this session. The operator confirmed successful testing. See [validation](https://github.com/yarilc/antigravity-container/blob/main/docs/validation.md#adoption-of-sandbox-ref-58-2026-12-05). For `hull-ref-1` (2026-12-05, renamed to `hull-cobalt`), the shared manifest, alignment and profile checks passed and the per-wrapper synthetic suites matched `main` with the 15 restricted platform failures and one socket error; on Rocky Linux 9 the setup cases passed apart from the fixture whose fake engine reports `amd64`; live runtime checks were unavailable. See the [validation record](https://github.com/yarilc/hull-cobalt/blob/main/docs/validation.md#adoption-of-hull-ref-1-2026-12-05). For `hull-ref-15`, the working-session adoption checks passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-cobalt/blob/0a98749475308d4043269fe658b3e020b999af82/docs/validation.md#adoption-of-hull-ref-15-2026-12-10). For `hull-ref-16`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-cobalt/blob/57a9661e7676d85886934357f1ce9c21d5627c92/docs/validation.md#adoption-of-hull-ref-16-2026-12-14). For `hull-ref-17`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-cobalt/blob/3ce5ee26f069eb2b22cff54b73ea1d06a7163d08/docs/validation.md#adoption-of-hull-ref-17-2026-12-14). For `hull-ref-18`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-cobalt/blob/2fdbba7060de61833f3b368741fcee11d8cc01e7/docs/validation.md#adoption-of-hull-ref-18-2026-12-15). For `hull-ref-20`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-cobalt/blob/cda411831d43961e7b82e3bd7b3468ad44250dad/docs/validation.md#adoption-of-hull-ref-20-2026-12-19). For `hull-ref-21`, the working-session adoption checks and the packaging dry-run passed, apart from failures and unavailable checks caused by the session. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-cobalt/blob/e2bdb505c53f8e4ade6a5ade9aeca8d375fed0e1/docs/validation.md#adoption-of-hull-ref-21-2026-12-22). For `hull-ref-22`, the working-session adoption checks and the packaging dry-run passed, apart from failures and unavailable checks caused by the session. Host runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-cobalt/blob/ca595d3fdd4e2787f19024ce99027be84bd19e6e/docs/validation.md#adoption-of-hull-ref-22-2026-12-23). | Operator session with tool use passed (2026-11-11, `google-account`, policy `antigravity-2026-11-11-v2`; 2026-11-23 on Windows); refresh and real-key Gemini API checks pending; synthetic Gemini streaming and tool call passed |
| OpenCode | Adopted `hull-ref-23`: shared launcher core | Shared launcher core, guard, qualification, read-only dependency mirrors from explicit profile files, provider CONNECT, basic and advanced setup, and a private session engine with sandbox-derived budgets. The macOS and Windows entries manage the dedicated Podman Machine with host-backed data. | WSL ABI 3: all runner modes passed on `sandbox-ref-28` (2026-11-23); Podman machine on Windows: setup, an OpenCode session with tool use (`openrouter-api`), native variables through `OPENCODE_CONTAINER_ENV_VARS` and the validation script on both PowerShell editions passed (2026-11-23); `sandbox-ref-37` shared manifest, alignment, static checks, build-context checks, host/docgen/Rocky 9 Python 3.9–3.12 synthetic suites passed in the working session (2026-11-30); `sandbox-ref-38` shared manifest, alignment, image pins, real-npm dependency mirror, mirror profiles and toolchains, Rocky 9 Python 3.9.25 mirror probes, proxy build-context probe, launcher, setup and unit discovery suites passed in the working session (2026-11-30), production WSL/Rocky Linux 9 and Windows checks scheduled after closure For `sandbox-ref-59`, tagged manifest and provider setup checks passed in the working session. Restricted fixture socket errors matched the previous wrapper baseline. Live runtime checks were unavailable. See the [validation record](https://github.com/yarilc/opencode-container/blob/main/docs/validation.md#adoption-of-sandbox-ref-59-2026-12-05). For `hull-ref-1` (2026-12-05, renamed to `hull-slate`), the shared manifest, alignment and profile checks passed and the per-wrapper synthetic suites matched `main`, and the restricted wrapper and setup cases passed on Rocky Linux 9; live runtime checks were unavailable. See the [validation record](https://github.com/yarilc/hull-slate/blob/main/docs/validation.md#adoption-of-hull-ref-1-2026-12-05). For `hull-ref-15`, the working-session adoption checks passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-slate/blob/2aad42473b047cb3f0a3984e182e1f5f2a20649e/docs/validation.md#adoption-of-hull-ref-15-2026-12-10). For `hull-ref-16`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-slate/blob/e0eed0bd70aa11f100b15cf7d98ba3ffe33ea0b2/docs/validation.md#adoption-of-hull-ref-16-2026-12-14). For `hull-ref-17`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-slate/blob/0c95b723b935ee10038f9f87ac45326233be6506/docs/validation.md#adoption-of-hull-ref-17-2026-12-14). For `hull-ref-18`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-slate/blob/36fdbe94bb7c57b6ec21ad09b344640a8b775fbf/docs/validation.md#adoption-of-hull-ref-18-2026-12-16). For `hull-ref-20`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-slate/blob/9ebdb6be9ed70a2d3aedc7dfbd0dea88d1979159/docs/validation.md#adoption-of-hull-ref-20-2026-12-19). For `hull-ref-21`, the working-session adoption checks and the packaging dry-run passed, apart from failures and unavailable checks caused by the session. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-slate/blob/172a6b77ff7f6488aea25ac6ea7a15d9304c13c4/docs/validation.md#adoption-of-hull-ref-21-2026-12-22). For `hull-ref-22`, the working-session adoption checks and the packaging dry-run passed, apart from failures and unavailable checks caused by the session. Host runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-slate/blob/9ca5a3730a44d0287d061aa4e9a98b838ec55184/docs/validation.md#adoption-of-hull-ref-22-2026-12-23). | Operator session with tool use passed (2026-11-11, `anthropic-api`; 2026-11-23 on Windows, `openrouter-api`); the `openai-api` and `opencode-zen` profiles pending; synthetic Chat Completions streaming and tool call passed |
| Pi | Adopted `hull-ref-23`: shared launcher core | Shared launcher core with dedicated macOS and Windows machine management, host-backed desktop state, guided setup and managed qualification. Private session container engine for image toolchains, read-only dependency mirrors from explicit profiles, and four Pi provider profiles. Basic setup offers the four API-key methods. The engine derives its budgets from the sandbox limits. | WSL ABI 3: all runner modes passed on `sandbox-ref-28` (2026-11-23); Podman machine on Windows: setup, a Pi session with tool use (`openrouter-api`), `PI_NPM_CACHE_SIZE` through `PI_CONTAINER_ENV_VARS` and the validation script on both PowerShell editions passed (2026-11-23); `sandbox-ref-36` shared manifest, alignment, static checks, OpenSpec merge preview and full non-runtime synthetic suites passed in the working session (2026-11-27), production WSL/Linux and Windows checks scheduled after closure. For `sandbox-ref-37`, reference-copy and alignment, synthetic wrapper and setup, mirror fixtures, and real Podman build-context probes passed in the working session (2026-11-30). Prepared runtime, live mirror and nested systemd/DNF checks are scheduled after closure. `sandbox-ref-38` passed the shared manifest, the mirror suite with a real npm client, the protected-release mirror catalog check, the Python 3.12 unit discovery (except two cases that need `git`, which passed on the host) and the Rocky 9 host-side suites in the working session (2026-11-30); its runner modes, host mirror validation with live `go get` and Windows checks are pending after closure For `sandbox-ref-57` (2026-12-04), 57 host checks passed and simulated qualification covered all four Pi profiles and CA staging. Live runner modes were unavailable in the session. See [validation](https://github.com/yarilc/pi-container/blob/main/docs/validation.md#adoption-of-sandbox-ref-57-2026-12-04). For `sandbox-ref-59`, tagged manifest and provider setup checks passed in the working session, including the provider methods aligned with OpenCode (`opencode-zen` replaces `gemini-api`); the restricted wrapper and setup cases passed on Rocky Linux 9. Restricted fixture socket errors on the host matched the previous wrapper baseline. Live runtime checks and the OpenCode Zen traffic measurement were unavailable. See the [validation record](https://github.com/yarilc/pi-container/blob/main/docs/validation.md#adoption-of-sandbox-ref-59-2026-12-05). For `hull-ref-1` (2026-12-05, renamed to `hull-quartz`), the shared manifest, alignment and profile checks passed and the per-wrapper synthetic suites matched `main`, and the restricted wrapper and setup cases passed on Rocky Linux 9; live runtime checks were unavailable. See the [validation record](https://github.com/yarilc/hull-quartz/blob/main/docs/validation.md#adoption-of-hull-ref-1-2026-12-05). For `hull-ref-15`, the working-session adoption checks passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-quartz/blob/c9e5ee35b2ea7656f226ddbf93aba4e1c8c495f0/docs/validation.md#adoption-of-hull-ref-15-2026-12-10). For `hull-ref-16`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-quartz/blob/5e28befd5df391df24e130479fb99ec3e83b0d00/docs/validation.md#adoption-of-hull-ref-16-2026-12-14). For `hull-ref-17`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-quartz/blob/f01ae57a8d8e973bd51a1385a169dca2b802b7ee/docs/validation.md#adoption-of-hull-ref-17-2026-12-14). For `hull-ref-18`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-quartz/blob/006f5ba006edd9126a518340674af951ea1b1977/docs/validation.md#adoption-of-hull-ref-18-2026-12-15). For `hull-ref-20`, the packaging dry-run and the other working-session adoption checks passed; `--setup-runtime` failed on a wrapper test defect that also fails before the adoption, which a later change fixes. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-quartz/blob/94d0484ad5d824c05fa3a7cfebea99ca94cc9af9/docs/validation.md#adoption-of-hull-ref-20-2026-12-19). For `hull-ref-21`, the working-session adoption checks and the packaging dry-run passed, apart from failures and unavailable checks caused by the session. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-quartz/blob/a497f0bb3daa5b8e12b1393373783940b48481e6/docs/validation.md#adoption-of-hull-ref-21-2026-12-22). For `hull-ref-22`, the working-session adoption checks and the packaging dry-run passed, apart from failures and unavailable checks caused by the session. Host runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-quartz/blob/3b49cab8533e3226c1c65ec93330c731b8588c65/docs/validation.md#adoption-of-hull-ref-22-2026-12-23). | Operator session with tool use passed (2026-11-11, `anthropic-api`; 2026-11-23 on Windows, `openrouter-api`); the `openai-api` and `opencode-zen` profiles pending; synthetic Chat Completions streaming and tool call passed |
| Rovo Dev | Adopted `hull-ref-23`: verified tagged shared copy | Rovo Dev CLI wrapper with a pinned ACLI image, empty image home, private account and plugin state, read-only opt-in skill mount, exact provider policy and Rovo Dev arguments | The `hull-ref-12` shared copy was verified in the wrapper before the family release; `hull-ref-13` adoption results and host checks remain pending For `hull-ref-15`, the working-session adoption checks passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-opal/blob/b75c7d076dd5919af1211b84459887914f6097b3/docs/validation.md#adoption-of-hull-ref-15-2026-12-10). For `hull-ref-16`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-opal/blob/0d758f0c71f6b13faefe9f3f474d3ed155c0fa6d/docs/validation.md#adoption-of-hull-ref-16-2026-12-14). For `hull-ref-17`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-opal/blob/cb49f65441b8dcc9860e7a9636bb803e65083821/docs/validation.md#adoption-of-hull-ref-17-2026-12-14). For `hull-ref-18`, the working-session adoption checks and the packaging dry-run passed. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-opal/blob/06b259b34c3aa49b732a0a0ebb65c9f4806db467/docs/validation.md#adoption-of-hull-ref-18-2026-12-15). For `hull-ref-20`, the packaging dry-run and the other working-session adoption checks passed; `--setup-runtime` and the default runner mode failed on wrapper defects that also fail before the adoption, which a later change fixes. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-opal/blob/9b41080b8796d6affb4abcbb7d86179e6893d422/docs/validation.md#adoption-of-hull-ref-20-2026-12-19). For `hull-ref-21`, the working-session adoption checks and the packaging dry-run passed, apart from failures and unavailable checks caused by the session. Native runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-opal/blob/a1f4b2e25280ffcab98556edb7785f2ca51c5b2b/docs/validation.md#adoption-of-hull-ref-21-2026-12-22). For `hull-ref-22`, the working-session adoption checks and the packaging dry-run passed, apart from failures and unavailable checks caused by the session. Host runner checks are pending. See the [adoption record](https://github.com/yarilc/hull-opal/blob/413bdd285fd00479921005d40489b3132248dd46/docs/validation.md#adoption-of-hull-ref-22-2026-12-23). | Real-account Rovo Dev verification is pending and requires separate operator authorization |

For each wrapper, record mode/default parity, operator policy authority, separate
maintenance permission, authentication/feature inventories, leftover delegation refusal, session engine containment,
kernel/ABI/bootstrap prerequisites, Unix and alternate-transport isolation,
denied named IPC, fixed-peer pairs and multiplexed transport, preserved file persistence, DNS/address controls,
TLS/CA compatibility, redacted diagnostics,
owned bounded cleanup, controlled bypass evidence, and separate authenticated
login/refresh/streaming/WebSocket evidence. No untested entry counts as passed.

## Limits

Destination filtering permits data to be sent to allowed services. The Claude
proxy binds an approved CONNECT hostname/address to exactly matching normalized
SNI in the initial TLS 1.2/1.3 ClientHello before forwarding client bytes, and
binds the retried ClientHello after a TLS 1.3 HelloRetryRequest the same way.
ECH/GREASE, missing/malformed/mismatched names and inspection limits/timeouts
fail closed. TLS 1.2 renegotiation is an accepted limitation: its ClientHello
is encrypted under the established session and the proxy never decrypts TLS.
This is not exclusive Anthropic application access: encrypted HTTP Host/authority,
content, domain fronting with matching SNI, and shared services remain opaque. Network activity performed remotely by provider-hosted tools is outside
the local boundary. Rootless/backend support must be based on controlled positive
and negative tests, not an `--internal` flag or a failed Internet request alone.

### Approved provider hosts

Base profile hosts
(policy revision `anthropic-2026-11-08-v2`):

| Profile | Allowed hosts (443) |
| --- | --- |
| `anthropic-api` | `api.anthropic.com` |
| `anthropic-account` | `api.anthropic.com`, `platform.claude.com` |

`claude.ai` and `claude.com` were removed from `anthropic-account` after a
static endpoint inventory of CLI 2.1.316 (OAuth code exchange and refresh at
`platform.claude.com`, account calls at `api.anthropic.com`, authorization pages
in the host browser); sessions now receive policy denials for them. A separately
named operator profile is required to re-add them.
The 2026-11-18 endpoint inventory of CLI 2.1.325 confirmed the same required
hosts for both base profiles. See the [validation record](validation.md#claude-code-21325-and-openspec-200-image-pins-2026-11-18).
The 2026-12-06 endpoint inventory of CLI 2.1.335 confirmed the same 18 Anthropic
and Claude hostnames and the same required hosts for both base profiles. See the
[validation record](validation.md#claude-code-21335-and-openspec-230-image-pins-2026-12-06).
The 2026-12-20 static inventory of CLI 2.1.352 found the same 18 hostnames. See the
[validation record](validation.md#agent-cli-update-2026-12-20).

### Credential-injecting interception (not implemented)

A stronger design would let the proxy hold the provider credentials and inject
them into requests, so the agent never sees them and requests carrying other
credentials could be refused. It requires terminating provider TLS in the proxy
with a local CA trusted by the agent, re-signing upstream certificates, moving
credential custody and refresh into the proxy, and parsing HTTP in a much larger
trusted proxy. It conflicts with this contract's no-decryption guarantee and the
client's end-to-end certificate validation. It is a separately evaluated option
only: it is not implemented and requires an explicit operator decision and its
own change. Provider tunnels continue to forward TLS end to end.


## N01–N14 implementation and acceptance map

| Source task | Claude implementation | Acceptance / remaining scope |
| --- | --- | --- |
| N01 | Operator modes, protected profiles and separate maintenance authority | Wrapper/policy tests; sibling rollout pending |
| N02 | Private network/PID/IPC plus ABI-3 Landlock and additive seccomp | Real guard IP/IPC/alternate-family tests and wrapper gate |
| N03 | Outside session-owned versioned multiplex proxy, exact CONNECT authority policy | Codec/parser/address/TLS/streaming/WebSocket tests |
| N04 | Protected installation, static guard digest, policy snapshot/session manifest | Path/alias/ancestor/ELF/digest/mount/readiness rejection tests |
| N05 | Non-forwarding agent resolver, trusted per-OPEN resolution, numeric connect | DNS/rebinding/mixed/special IPv4/IPv6 and UDP/QUIC bypass tests |
| N06 | Consistent proxy/bypass variables, confined loopback relay, TLS unchanged | Synthetic real CLI/SSE tool and transport checks; real account request/refresh passed; long-lived/WebSocket transport covered by controlled fixtures |
| N07 | Leftover exact delegation opt-in refused before any engine query; session engine containment | Real mode/state/shell/YOLO grid; engine containment checks (qualification and runtime) |
| N08 | Unique ownership, recovery, one bounded shutdown budget | Concurrent/failed/interrupted setup, proxy death, stalled cleanup and statuses |
| N09 | Explicit host maintenance gate, immutable/prepared artifacts | Build/context/preflight tests; unrelated destinations remain denied |
| N10 | Protected bounded normalized destination/reason diagnostics | Secret/control-character/framing fuzz and real denial-log checks |
| N11 | Credential-free guard/proxy/wrapper and legacy positive controls | Mandatory account task 6.5 completed with scoped manual evidence; real-key check 6.4 is optional/unavailable |
| N12 | README/help/AGENTS, OpenSpec deltas, contract/parity and versioned evidence | Strict validation; main-spec sync/archive is a separate workflow |
| N13 | Dated installed-version API/account endpoint inventories | Account login/reuse/refresh passed; real-key API optional/unavailable |
| N14 | Version-supported optional-traffic controls and existing single-file CA trust | Native/YOLO/shell, actual synthetic Bash tool and CA checks; real login/reuse/refresh passed |

## N15–N17 destination-binding acceptance map

| Item | Implementation | Required acceptance |
| --- | --- | --- |
| N15 | Provider help/setup/security guidance distinguishes CONNECT/address, initial TLS SNI and encrypted application routing | Review visible guarantees and ECH/GREASE compatibility guidance |
| N16 | Trusted proxy ClientHello parser/gate, bounded buffers/deadline, redacted denials and mandatory `tls-clienthello-sni-v2` identity (retried ClientHello binding added by N22) | Unit/proxy tests plus controlled production acceptance; old readiness fails before agent sentinel |
| N17 | Controlled two-name shared-address TLS fixture with verified certificates and upstream byte counters | Matching success, alternate-name positive control, mismatched zero-byte rejection, fragmentation/limits/concurrency/failure checks and API/account inventory coverage |

Current measured status belongs to `docs/validation.md`. Parser and upstream-stub
checks do not establish production guard acceptance. Historical real login and
refresh results do not certify the revised proxy; real authenticated rechecks
need separate authorization. N01 sibling rollout remains pending.
