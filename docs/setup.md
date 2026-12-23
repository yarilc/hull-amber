# Interactive sandbox setup

The durable contract is [container-setup](../openspec/specs/container-setup/spec.md).
The [archived change](../openspec/changes/archive/2026-11-07-add-interactive-container-setup/)
retains the design, completed tasks and delta specifications.

Setup is the mandatory first step for new users. Run
`./hull-amber.sh --hull-setup` from a reviewed checkout on Linux or
macOS, or `.\hull-amber.ps1 --hull-setup` from PowerShell on Windows.
Guest setup runs as the non-root user who will use the sandbox. Install Podman,
its rootless dependencies, host Python 3, Bash and GNU coreutils in the
environment that runs setup. Setup requires a terminal and a standalone setup
command. `--hull-help` remains available without loading preferences or
starting a sandbox machine.

## Choices and preparation

Run `--hull-setup` for routine setup. Press Enter to accept a default.

| Question | Default |
| --- | --- |
| Agent memory limit | `6g` |
| Agent CPU limit | `4` |
| Agent process limit | `1024` |
| Trust a host CA bundle? | `no` |
| CA bundle file, if trust is enabled | `/etc/ssl/certs/ca-certificates.crt` |

Invalid budgets are asked again. On Windows and macOS, the entry asks about
importing host CAs before guest setup. Basic setup uses that answer and selects
the imported Linux bundle automatically when enabled. Advanced setup can use a
custom bundle readable inside the Podman Machine.

Basic setup selects `provider` with Claude account authentication on a fresh
installation. It defaults to shared state and the current workspace, enables
`HULL_AMBER_YOLO` and uses machine-local defaults for omitted paths. On rerun it
keeps applicable settings such as a saved provider authentication method and
session lifetime, and offers the same budget and CA defaults. It prints
authentication follow-up when needed.

Run `--hull-advanced-setup` to choose networking, account or API
authentication, shared or isolated state, worktree scope, permission bypass,
installation paths, the Podman endpoint, session lifetime and maintenance.
Provider authentication selects the corresponding protected `anthropic-account`
or `anthropic-api` policy. On a fresh installation, advanced setup offers
provider/account, shared state and ordinary Claude approvals by default.
It offers saved settings on rerun. Mirror mode prepares the confined mirror
service and private profile library without provider authentication.

Basic setup checks explicit, saved and default Unix endpoints for a verified
same-host rootless Podman service. If none works, start the service or set
`CONTAINER_HOST` to its Unix endpoint before rerunning. On Windows and macOS,
check the selected Podman Machine and its service. Advanced setup can offer to
start the user socket with consent. If no service is reachable or startable,
advanced setup offers unrestricted networking only after explicit confirmation.

The managed launcher uses the saved network choice unless overridden.
An unset or empty effective `HULL_AMBER_NETWORK` selects `provider` and
requires the protected provider installation. Offline and mirror modes cannot
reach the Claude API.

The setup plan lists the values. They are saved in schema 3 preferences and
supplied by the managed launcher as `HULL_AMBER_MEMORY_LIMIT`,
`HULL_AMBER_CPU_LIMIT`, `HULL_AMBER_PIDS_LIMIT` and
`HULL_AMBER_RUN_TIMEOUT` unless those are exported. Setup smoke and
qualification use the saved values. An exported value overrides the saved value
for that invocation. Managed restricted launches qualify the effective settings
when matching evidence is unavailable. Preferences saved by an
earlier release are upgraded: schema 1 gets the default budgets proposed, and
schema 1 and 2 lose the removed host Podman delegation settings. Saved
preferences that still enable delegation stop every managed launch with
guidance to rerun setup, which states that delegation was removed and that
image toolchains replace it, and saves the preferences without it.

Setup smoke, qualification and optional login run in a private temporary
workspace, never in the directory from which setup was started. Ordinary
launches refuse sensitive workspace roots such as `/`, your home, system
directories and WSL drive roots unless exact
`HULL_AMBER_ALLOW_UNSAFE_WORKSPACE=1` is set.

Operators can still invoke a manually prepared wrapper with explicit `offline`,
`provider` or `unrestricted` mode. All existing prerequisites, protected paths,
qualification and authority checks apply. Image maintenance additionally
requires exact `HULL_AMBER_MAINTENANCE=1`; that consent alone does not select
a mode. Help and standalone setup/qualification retain their own dispatch checks.
Standalone `--hull-qualify` qualifies the same default mode when no mode
is set and can run only fixed controls, never a supplied application command.

An unset or empty `HULL_AMBER_NETWORK` selects `provider`, Claude's
default. Without a protected installation or the saved provider settings, the
launch stops with setup guidance; managed launchers supply the saved mode and
settings. Install the updated protected wrapper through setup, or update and
requalify a manual restricted installation: changing the entry script, the
shared launcher core `launcher/core.sh` or the agent part `agent/launcher.sh`
invalidates the old qualification identity. Existing activation and
last-working-release rollback remain unchanged.

Rerun `--hull-setup` after upgrading the toolchain support in the installed
release. Add toolchains with `--hull-toolchain`. Sessions mount the
library read-only at `/toolchains`. With a host sandbox directory active,
setup offers to restore saved recipes that are missing from the guest library
after activating the release. You can also use `--hull-toolchain restore`.
`--hull-toolchain add` pulls digest-pinned images and downloads
SHA-256-pinned archives without maintenance consent, because it runs no code
while fetching; it never builds an image, and image builds keep requiring
`HULL_AMBER_MAINTENANCE=1`. After it selects a new release, setup reruns
the check of each installed toolchain verified on another base image, with the
new runtime image, and prints `Re-verifying toolchains checked on another base
image: …` followed by one result per toolchain. A failed check does not fail
setup; that toolchain gets no default environment until
`--hull-toolchain verify <name>` succeeds. Setup checks nothing when every
toolchain was verified on the new base.

OpenSpec is not part of the runtime image or of the wrapper's shared state.
To use it, register the standalone [`openspec-toolchain`](toolchains.md#standalone-toolchain-repositories)
kit with `--hull-toolchain add`. Its configuration persists as [toolchain state](toolchains.md#toolchain-state)
at `<area>/openspec/.config/openspec/`: `<area>` is `~/.config/hull-toolchain-state`
on native Linux and `<host_root>/shared/.config/hull-toolchain-state` on macOS
and Windows Podman Machine hosts. Move an existing configuration there by hand
with sessions stopped, as described in the [README's migration note](../README.md#everyday-usage).

The N23 transport update also requires matching protected code, runtime image
and immutable proxy image: both images embed the multiplex implementation.
Prepare them under explicit maintenance consent and rerun setup or manual
qualification; old code/image fingerprints cannot authorize the candidate.
Existing running sessions keep their original transport and need a restart to
gain stream-failure isolation. Failed qualification keeps the previous activation.
Rollback uses the previous protected release with its matching images and a
currently valid report, requalifying when required. No fallback network mode is
selected during update or rollback.

Provider mode authorizes CONNECT hostname/address and requires matching SNI in
the initial TLS ClientHello, and in the retried ClientHello after a TLS 1.3
HelloRetryRequest, before forwarding client bytes. TLS 1.2 renegotiation is
encrypted and not inspected. It preserves
end-to-end certificate verification. ECH (including GREASE), missing/malformed or
different names and inspection timeout/overflow fail closed. Encrypted HTTP
Host/authority, shared-service routing and provider forwarding remain opaque;
this does not guarantee exclusive access to Anthropic applications. Allowed
services can still receive session data.

The setup plan names the provider profile used for remote inference.
For the destinations allowed by each profile, see the README. Scripts that drive
the setup prompts should omit the former provider acknowledgement answer.
Both setup commands reuse the first mirror acknowledgement in the protected
installation. Approved dependency upstreams can observe request paths and timing.

The candidate image and protected release must both implement
`tls-clienthello-sni-v2`; missing/old enforcement identity fails readiness before
agent startup and candidate activation. Deploy matching code and image together.
Unsupported clients require a supported non-ECH configuration; failures never
trigger unchecked tunneling. A rollback to a historical release also removes
this guarantee; use offline mode if the stronger boundary is required until a
compatible candidate passes. Existing maintenance consent and rollback remain
in force.

Restricted modes admit native Linux and WSL2 x86_64 with usable Landlock ABI >= 3,
rootless same-host Unix Netavark/Podman >= 4.9 and standard OCI seccomp, followed
by mandatory local qualification. There are no exact kernel pins or server upper
bounds. Enabled SELinux/AppArmor is permitted without guaranteeing compatibility;
denials stop preparation while policies stay active. Setup diagnoses missing
Podman, UID/GID mappings/helpers, runtime directories and unsupported engines.
Fix those host prerequisites separately. Setup never installs host packages,
uses sudo, edits subordinate-ID mappings, enables lingering, changes WSL init,
disables security policy or silently selects unrestricted networking.

When the verified engine reports SELinux enabled
(`podman info --format '{{.Host.Security.SELinuxEnabled}}'`), the plan lists each
planned state directory, the toolchain library, existing toolchain state
subdirectories under `<shared_dirs_base>/.config/hull-toolchain-state`, and any
existing guest cache roots (`${XDG_CACHE_HOME:-$HOME/.cache}/hull/projects` and
`${XDG_CACHE_HOME:-$HOME/.cache}/hull/mirror`)
that confined containers cannot use yet:
`label for container use (SELinux, container_file_t:s0, recursive): <path>`.
A directory needs no label when it already has the shared container label or
lies on a filesystem mounted with a fixed `context=` option, such as the Podman
machine's host share on a Mac. Applying the basic plan or approving the advanced plan covers the listed labels. After preparing the state directories, setup creates a missing
library, labels each listed directory with `chcon -R -t container_file_t -l s0`
and reports `Labeled for container use (SELinux): <path>` among the persistent
preparation effects. Per-session guest scratch mounts (`/hull-scratch`, ephemeral
home, profile `scratch_dirs`, and `READONLY_STATE=1` scratch caches) use private
`:Z` labels at launch without touching host state, while shared project caches
and the trusted proxy-only mirror cache use `container_file_t:s0`. A failing `chcon` stops setup with its error. Setup also
labels its disposable smoke workspace, which it removes afterwards, and stages
any opted-in host CA bundle as a private `0400` copy in a labeled temporary
directory for `build-ca` image build secrets without relabeling the operator's
CA file. It never lists or labels an operator workspace, and host-sandbox control
directories (`machine.json`, `preferences.json`, `shared/mirrors/`, `shared/acl/`,
`shared/toolchains/`, and `shared/.agents`) remain excluded from writable state
mounts. `container_file_t` is a customizable
type in the targeted policy, so a plain `restorecon` keeps the labels. Rerun
setup after `restorecon -F` or a forced relabel of the operating system has
reset them; launches stop with that guidance until then.

Every agent container, in every mode, and every provider proxy drops all
capabilities and enables no-new-privileges. Setup smoke verifies zero capability
sets, no-new-privileges and the effective agent `memory.max`, `pids.max` and
`cpu.max` in every mode. Provider proxies additionally receive 256 MiB and 128
processes.
Setup adapts to the cgroup v2 controllers the rootless engine delegates
(`podman info --format '{{.Host.CgroupControllers}}'`). Reported controllers
count as delegated only with the `systemd` cgroup manager
(`{{.Host.CgroupManager}}`): a rootless `cgroupfs` engine, such as a Podman
machine on WSL, reports every controller and applies none, so the plan prints
`enforced agent budgets: none` and names the `cgroupfs` manager. A budget whose
controller is not delegated is not enforced: the setup plan, the smoke and every
launch name it, and setup continues without asking. Without `pids`, the process
budget falls back to a per-session process rlimit at the saved value, set by
the session's first process, when the engine kernel
(`podman info --format '{{.Host.Kernel}}'`) is Linux 5.14 or later. The plan then prints
`agent process budget enforced through the process rlimit (1024 tasks of the session user, threads included)`,
and the smoke compares the effective `Max processes` with the saved budget. On
older or unrecognized kernels the plan line names the reason the fallback was
not applied. Enforced budgets are still verified exactly, unenforced ones must
be absent, and the enforced set and the process-budget mechanism are bound into
restricted qualification. Without memory or process budgets an agent can
exhaust host memory or processes for your user; without a CPU budget it can
saturate every CPU. Provider proxy process budgets use the same fallback.
The installed wrapper verifies the effective limits and proxy hardening before
its smoke agent starts. An ignored delegated limit or an incompatible image
makes setup incomplete and preserves the previous working release. Setup never
adds privileges, changes host security policy or asks for host changes.

Before activation, setup runs `--hull-qualify` against its protected
candidate using fixed disposable IP/IPC/TLS controls and no real credentials.
Only a complete passing result is published atomically under the release's
private `qualification/` directory. A failed or interrupted candidate keeps the
previous release selected. Authentication remains a separate status.

Rerun setup from the updated checkout to deploy automatic qualification to an
existing installation. The installed command runs the fixed gate before starting
Claude if current evidence is missing, including after a guest reboot. That
first launch can take longer and shows qualification progress.
`--hull-qualify` remains available for diagnostics and manually prepared
installations. Help and unrestricted launches do not require a report.

For the provider idle-channel fix, rerun setup from the updated reviewed checkout
so both the runtime and proxy images contain the same updated multiplex receiver. Install the matching
protected release and let normal qualification regenerate reports for its changed
code and immutable image identities; an old report must not be copied or reused.
The guard ABI and mux wire version remain unchanged. Relaunch existing sessions:
their preconnected channel cannot be repaired after closure. The optional
`bash tests/run-runtime.sh --guard-idle` check documented in `network/README.md`
verifies reuse after a real 305-second pause without authentication. Rollback
uses the retained last-working release and its normal qualification checks;
the previous receiver still has the five-minute inactivity defect.

Reports bind kernel/boot, ABI, engine/backend/security artifacts, protected code,
immutable images, selected policy/profile, CA trust and hardening. Managed
launches qualify changes to those inputs before starting Claude. Unobservable
active LSM policy state forces a new gate on each ordinary launch.
Unsafe reports and failed or unavailable controls block startup.
Setup distinguishes `locally-qualified` from an exact `release-measured` record.
Local success is not a claim about every native distribution, LSM or auth flow.

For restricted launch, setup verifies the selected same-host rootless Unix
service. `default` derives the socket from the current
`XDG_RUNTIME_DIR` (or `/run/user/<uid>`) on every invocation; an explicit
`unix:///absolute/socket` is retained literally. `local` is available for
unrestricted launch. When a restricted mode is chosen and
the saved endpoint is `local`, setup proposes `default` instead. TCP/SSH, named contexts and implicitly
remote engines remain unsupported. Bind/build paths must exist at their real
absolute paths on that same Linux host, including when running from a container.

When available, advanced setup can run `systemctl --user enable --now podman.socket`
after separate confirmation. This persistent user-service change gives no
session access to the socket. Without a working user manager, setup
prints foreground `podman system service --time=0` instructions and stays
incomplete until an endpoint is verified. It does not leave a background daemon
or repair an administrator-owned `/run` directory. A service enabled before
later cancellation is reported and retained, since other clients may use it.

Basic setup displays and applies the plan, refreshes the prepared images and
recompiles the guard where applicable. Advanced setup offers separate refresh
and apply questions. Builds and pulls are
host maintenance: their network traffic, including build-time package downloads,
is outside runtime egress filtering even when the chosen session mode is offline.
Preparation needs outbound HTTPS (443) to the container registry (`docker.io`),
Debian (`deb.debian.org`), Alpine (`dl-cdn.alpinelinux.org`) and npm
(`registry.npmjs.org`); it does not need port 80. Debian packages are fetched
over verified HTTPS, so hosts that block plain HTTP can still build. On networks
that intercept TLS, answer yes to host CA trust and select a bundle containing the
interception CA: setup passes it to the runtime image and guard toolchain builds
as a non-persisted build secret. Without it, such builds fail with a certificate verification error.
On Windows and macOS, enable host CA import in the desktop setup so the Podman
Machine provides the imported bundle to guest setup.
Consent grants exact maintenance authorization only to these preparation
commands. It is not saved or enabled for subsequent ordinary launches.

Every mode needs a runtime image; restricted modes also need the static guard
and its digest manifest. Mirror and provider modes additionally need the
immutable egress proxy image (including the protected mirror catalog and
`network/.containerignore` inputs) and a private egress runtime directory;
provider also needs the selected policy. Advanced setup can reuse suitable
inspected artifacts and prepares missing ones from the existing recipes.
Compiler tools are installed only in the pinned toolchain image. Compilation
uses that immutable image without networking. Failed recipe/package acquisition
does not change pins automatically; resolve the reported maintenance stage and
rerun. Unrestricted mode skips the guard/toolchain/proxy, offline skips the
proxy/authentication, and mirror skips authentication.

Every mode also gets the session container engine image, which every session
runs unless `HULL_AMBER_ENGINE=0`. Setup builds it from
`launcher/engine/Containerfile` on a digest-pinned `quay.io/podman/stable` `-immutable` tag, with
no network access in the build, and tags it `<engine image>:setup-<release>`.
It reuses the previous engine image when the engine inputs (the Containerfile,
its configuration and entrypoint) are unchanged and no refresh was requested.
On every run, setup also derives the engine's seccomp profile from the engine
host's default profile (`podman info --format
'{{.Host.Security.SECCOMPProfilePath}}'`): the only change is that `sethostname`
and `setdomainname` are always allowed, so nested containers get their own host
name. The profile is written to `launcher/engine/seccomp.json` in the release,
and its SHA-256 is saved with the engine image ID; a changed host default
therefore gives a new profile and a new qualification identity.

### Dependency mirror profiles

Manage profiles from the host with `hull-amber --hull-mirror list`,
`--hull-mirror add <name|profile.json>`, `--hull-mirror remove <name>`
and `--hull-mirror verify [<name>]`. Verification uses the trusted HTTPS
and address checks (compatible with host Python 3.9+) and reports the result for
each upstream. The private library is shared across wrappers at
`${XDG_DATA_HOME:-$HOME/.local/share}/hull-mirrors`. On Windows the managed
launcher uses that directory inside Podman Machine. A catalog name refers to a
profile under the protected release's `setup/mirror-catalog/`.

An operator file uses JSON with `schema` set to `1`, a `name`, a `revision`,
a Boolean `default` and an `upstreams` array. Each upstream has an `id`, an
`ecosystem` and an HTTPS `base_url` directory prefix. A LAN repository also
lists its approved IP `addresses`. A Go upstream names its approved
`module_prefixes` and can declare an optional separate `sumdb` origin
(`{"base_url": "https://sum.golang.org/"}`, with optional LAN `addresses`). A
split repository can also list `artifact_bases`. Each
entry names one HTTPS `base_url` and can declare its own LAN `addresses`.
On native Linux and standalone WSL, keep these files in native protected
storage outside the workspace and state mounts, including the parent workspace
when worktree scope is selected. Through the Windows entry, operator profile
files may also live on a local Windows drive outside the workspace, widened
worktree, state and Windows entry directories; the installed library itself
always stays in protected native storage inside the Podman machine. A profile
contains only routing information.

In a mirror-enabled session (`mirror` or `provider` mode), installed profiles
marked as defaults are selected in name order. A project can select other
installed profiles in `.hull-mirrors.json` at its workspace root. The file
contains a single `profiles` array. Selections from the file follow its array
order, with matching default toolchain declarations (`registries`) appended in
toolchain name order. The launcher keeps the first occurrence of each name,
warns about uninstalled names requested by `.hull-mirrors.json`, silently
omits uninstalled names declared only by toolchain `registries`, and reports
the selected revisions. Edits apply to subsequent sessions. Existing installed
catalog toolchains can be refreshed to pick up updated `registries` and `notes`
by rerunning `hull-amber --hull-toolchain add <name>`.

For DNF, configure a scenario repository with `baseurl` pointing to the
active local mirror URL and `gpgcheck=1`. Set `gpgkey` to the distribution or
operator signing key already trusted inside the target. Enable
`repo_gpgcheck=1` for repositories that publish signed metadata. Use only the
scenario repositories during the test. For example:

```ini
[scenario-rocky]
name=Rocky Linux 9 BaseOS through the dependency mirror
baseurl=http://127.0.0.1:18081/mirror/rocky9/baseos/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-Rocky-9
```

Run `dnf --disablerepo='*' --enablerepo=scenario-rocky --refresh makecache`,
then use the same repository selection for package installation. A nested
Podman container or build step joins this session's network namespace with
`--network=host` and uses its already registered images with `--pull=never`.
For a split RPM repository, append the entire upstream base path to the
mirror URL. This keeps relative RPM paths inside the same local upstream
route while allowing only approved upstream artifact prefixes.

The catalog ships Rocky Linux 9 x86_64 BaseOS, AppStream and Extras under
`rocky9`. The `al2023` profile covers Amazon Linux `2023.12.20261120` on
x86_64. After installing it, use the `core` local route and append the
`/al2023/core/guids/<guid>/x86_64/` path from its catalog `base_url`.
When reviewing a new AL2023 release, review its upstream prefixes in
`hull-core` before updating the catalog.

The catalog also ships four opt-in (`default: false`) public language profiles:
`maven-central`, `pypi`, `npm` and `crates-io`. Add them by name with
`hull-amber --hull-mirror add <name>` and verify with
`hull-amber --hull-mirror verify`. Matching language toolchains in
the catalog declare these profile names in `registries` and print mirror
guidance when added.

With an active Maven upstream (`maven-central`), the launcher sets Maven 3.9's
`MAVEN_ARGS` to the generated settings path. To select it explicitly, pass
`mvn --settings /opt/hull-egress/client/maven-settings.xml`. The settings
apply to dependency and plugin repositories for the Maven invocation.

For PyPI (`pypi`), use the index origin root as `base_url` and approve any
separate wheel or source-distribution prefixes under `artifact_bases`. The
launcher sets `PIP_INDEX_URL` to the local `/simple/` route. The mirror
preserves the hashes and metadata attributes the client needs to verify and
select files.

For npm (`npm`), the launcher sets `npm_config_registry` and disables automatic
audit requests. Approve any separate tarball origin under `artifact_bases`.
Use a lockfile generated with the active mirror settings, or a lockfile whose
resolved URLs already point within its approved routes. Rejecting registry
write requests is part of the mirror policy.

For Cargo (`crates-io`), use `cargo --config /opt/hull-egress/client/cargo.toml fetch`.
The generated file selects the approved sparse index and replaces the default
crates.io source. Approve the crate download prefix under `artifact_bases`.

For Go, the generated environment uses one `GOPROXY` URL, with the checksum
database enabled (`GOSUMDB=sum.golang.org`). Because `module_prefixes` are an
explicit operator trust decision, Go is configured through an operator profile
rather than a wildcard catalog entry. Public `https://proxy.golang.org/` does
not serve `/sumdb/sum.golang.org/supported`, so declare `sumdb` pointing to
`https://sum.golang.org/`; the mirror then answers `/sumdb/sum.golang.org/supported`
locally with `200` and forwards verified checksum lookups for approved modules
to `sum.golang.org`. Corporate Go proxies that already serve
`/sumdb/sum.golang.org/` natively can omit `sumdb`. For `@v/list` and `@latest`
discovery probes on strict path-segment ancestors of an approved prefix (for
example `golang.org/@v/list` when `golang.org/x/text` is approved), the mirror
returns a local `404` without contacting any upstream. `probe_path` selects a
small approved module index when the first prefix is a broad host or org prefix:

```json
{
  "schema": 1,
  "name": "go",
  "revision": "1",
  "default": false,
  "upstreams": [
    {
      "id": "goproxy",
      "ecosystem": "go",
      "base_url": "https://proxy.golang.org/",
      "probe_path": "golang.org/x/text/@v/list",
      "module_prefixes": ["golang.org/x/text", "github.com/google/uuid"],
      "sumdb": {
        "base_url": "https://sum.golang.org/"
      }
    }
  ]
}
```

## Managed installation and launch

Default native Linux paths (in the guest when using Podman Machine):

- Installation: `$HOME/.local/lib/hull-amber` on native Linux storage.
- Command: `$HOME/.local/bin/hull-amber`.
- Egress state: `$HOME/.local/state/hull-amber-egress`.
- Optional fresh isolated home: `$HOME/.local/share/hull-amber/home`.

The source may be on a Windows mount. Installation and executable guard output
need native Linux storage with protected ancestors. On the desktop launchers,
the verified [host sandbox directory](#macos-and-windows-with-podman-machine)
supplies the default private state paths. Setup copies the files in its input
manifest.

Every manifest input must have LF line endings. Bash cannot run a script with
CRLF line endings. Setup refuses an input that contains a carriage return,
names the file, and creates no release. The repository's `.gitattributes`
keeps scripts LF even when Git for Windows has `core.autocrlf=true`. However, a
clone made before that file existed keeps its CRLF working files. In such a
checkout without local changes, rewrite the files with LF:

```bash
git rm -r -q --cached . && git reset --hard
```

Cloning the repository again works too. `git add --renormalize .` does not
help: it fixes the index, not the working files.
Group/other-writable ancestors, unsafe existing modes and paths overlapping the
writable workspace/worktree/state are rejected without recursive repairs.
An existing safe flat manual installation can coexist with managed releases.
An absent installation directory is created with mode `0700`. An existing
caller-owned `0755` installation root is accepted without changing its mode:
installation code requires write protection, while credential/state directories
and managed releases retain their private permission checks. Invalid ownership
or inaccessible existing roots are diagnosed before maintenance confirmation.

The configuration directory, or the isolated state directory, must belong to
the caller, permit read/write/traverse access and deny all group/other
permissions. For state on a Windows drive, the Windows entry verifies private
NTFS access before the guest admits it under the host sandbox root. Whether
shared directories (the profile's `native.shared_dirs`;
the wrapper declares none) must also be private depends on the optional
profile field `native.private_shared_dirs`:

- `false`, the default and the wrapper's value: shared directories are created
  privately when missing and must be accessible. Existing modes are kept.
- `true`: the wrapper refuses non-private shared directories. Setup then checks
  them the same way as the configuration directory, before any image work.

A refusal names the path and the reason: not a directory, another owner,
missing access, or group/other permissions with the observed mode. Setup never
changes permissions itself; for example, a host tool that created a directory
with mode `755` is reported with the fix `chmod 700 <path>`, or with native
Linux storage when the filesystem does not enforce Unix modes. The setup
summary calls a state directory `private` only when it passed this check;
other directories are listed as `shared`.

Each `releases/<id>/` contains its runtime/setup/build inputs and private
versioned `setup.json`. `current` selects the active release. Setup holds
`.setup.lock` during preparation/activation and publishes the pointer only after
the candidate smoke check passes. A failed candidate is removed; the last
working release and credential state are preserved. Concurrent setup fails with
a busy message. Remove a stale empty `.setup.lock` only after confirming that
no setup process is active. An unrelated command file or reserved-path symlink
is never overwritten.

Use the absolute completion command, or add its directory to PATH yourself:

```bash
cd /path/to/my-project
"$HOME/.local/bin/hull-amber"
"$HOME/.local/bin/hull-amber" --hull-shell
"$HOME/.local/bin/hull-amber" --hull-setup
```

Setup does not edit shell startup files. If the command directory is absent from
PATH, the plan and completion output
show a shell-quoted `export PATH=/absolute/command/directory:"$PATH"` command and
suggest adding that line to the appropriate shell startup file for persistence.
The managed command loads validated
non-secret JSON and execs the installed wrapper; preferences are never sourced
as shell code. It preserves current directory, stdin, arguments, terminal and
exit/signal handling. Settings provide defaults only for variables absent from
the environment. Explicit values, including empty values, take precedence and
must pass normal validation. A nonempty `CLAUDE_CONFIG_DIR` conflicts with an
isolated home; unset it deliberately rather than expecting setup to discard it.

The installation and command remain outside writable mounts on every managed
launch, including unrestricted mode. A future worktree parent containing them
is rejected with relocation guidance. Rerun setup to change saved workspace
scope, or invoke the installed wrapper directly for per-invocation choices.
The invoked command's own path is checked as well as the configured path,
including relative invocation, copied dispatchers and symlink aliases. A command
or alias inside the effective writable workspace/state is rejected before launch.
When setup changes the managed command path, it retires the previous owned
command after publishing the new one. A retirement/publication failure restores
the previous activation and leaves the previous command intact. The plan names
the command to be retired; unrelated files are never removed.

Existing dispatchers from before this path-check protocol are upgraded
atomically by setup. Such a dispatcher can still request help/setup, but normal
launch against the new helper fails closed until the upgrade. Run setup from the
updated checkout to install both matching components; no image refresh is needed.
Direct `hull-amber.sh` retains its existing environment-based behavior and
does not load a global configuration. Managed help bypasses preferences and
Python, including when preferences are corrupt. Setup rerun uses saved choices;
to repair invalid JSON, first review/restore the affected file or use a reviewed
checkout and a different installation root.

Rerunning from the installed command reconfigures that installed source version.
To install updated source, run setup from the reviewed updated checkout and
select the same installation root. Runtime images use distinct candidate tags;
proxy, engine and toolchain references are immutable IDs. An explicitly
authorized ordinary `--hull-build` still operates on the selected named runtime
image and is separate from setup's release transaction.

Shared host stores are not guaranteed backward-compatible across Hull upgrades.
All Hull wrappers on a host share the toolchain library (`hull-toolchains` and
host-saved recipe snapshots on macOS/Windows), dependency mirror profiles
(`hull-mirrors`), and project egress ACLs (`hull-acl`). Before upgrading Hull to
a new version, remove existing entries from each shared store; after upgrading,
reload them:

```bash
# Before upgrading Hull:
hull-amber --hull-toolchain list
hull-amber --hull-toolchain remove <name>
hull-amber --hull-mirror list
hull-amber --hull-mirror remove <name>
# In each project directory that defines ACLs:
hull-amber --hull-acl list
hull-amber --hull-acl remove <id>

# After upgrading Hull (run setup from the reviewed updated checkout):
hull-amber --hull-toolchain add <recipe.json>
hull-amber --hull-mirror add <profile.json>
# In each project directory that needs ACLs:
hull-amber --hull-acl add <rule>
```

On macOS and Windows, `--hull-toolchain remove <name>` also deletes the
matching host-saved recipe snapshot under `~/.config/hull/shared/toolchains/`.
Removing entries from these stores never touches wrapper credentials, project
files, or persistent toolchain state (`~/.config/hull-toolchain-state/` on
Linux/WSL, or `~/.config/hull/shared/.config/hull-toolchain-state/` on macOS and
Windows).

The first release whose session engine runs nested containers on the kernel's
overlay file system needs the toolchain image store rebuilt once. Earlier
releases wrote the store's layers for fuse-overlayfs, which containers/storage
records as `true` in `.images/storage/overlay/.has-mount-program` inside the
library. Before it prepares anything, setup checks that marker:

- With no installed toolchain listing an image, setup lists the deletion of the
  old store in its plan and deletes it after your consent, once no session
  engine uses it. The next image toolchain you add creates the store again.
- On macOS and Windows, with image toolchains installed, setup stops. Close the
  wrapper sessions, remove the dedicated machine (`podman machine stop hull`,
  then `podman machine rm hull` for the default machine name), and rerun setup:
  it recreates the machine and offers to restore the toolchains saved on the
  host. Everything inside the machine can be recreated this way, except local
  images: setup names the toolchains that use one, and the restore reports
  them. Build each of those images again in the new machine, for example with
  the kit that built it, and add the recipe that build writes with
  `--hull-toolchain add <recipe.json>`; then run `--hull-toolchain restore`
  again for the toolchains that require them.
- On native Linux, with image toolchains installed, setup stops and names them.
  Remove them with `--hull-toolchain remove <name>`, which the installed release
  still runs, rerun setup, and add them again with
  `--hull-toolchain add <recipe.json>`.

Until the store is rebuilt, `--hull-toolchain add`, `restore` and `verify`
refuse image toolchains, and sessions start their container engine without
the library's image store and warn. Rolling back to an earlier release keeps
working, because its engine reads the new store; its toolchain command marks
the store `true` again, though, so moving forward afterwards needs the rebuild
once more.

The previous release is retained. For rollback, stop setup updates, take the
same installation lock, inspect the previous release and its `setup.json`, then
atomically replace `current` with a symlink to that release. Alternatively run
the prior manual wrapper with its explicit environment. Never delete state to
roll back. Automatic pruning is not provided. A setup that does not activate
its candidate, because it failed, was cancelled or was interrupted, removes the
`setup-<release>` tags it created for that candidate (runtime, engine, proxy,
toolchain), including the tags it added to images it reused. It keeps every
other name of those images, and reports an image left without a name with
`podman image rm <id>`. Enabled user sockets and other
persistent effects remain and are reported; setup does not remove shared
engine resources or undo service enablement automatically.

Each wrapper owns its setup image IDs. Setup labels the proxy, engine and
guard toolchain images it builds with `io.hull.product=<wrapper>`, so different
wrappers on the same Podman engine get distinct immutable image IDs while
Podman still shares their underlying filesystem layers on disk. Multiple
releases of the same wrapper can still share an image ID when build inputs are
unchanged, and pre-migration installations built before this label existed may
still share an unlabeled image ID across wrappers until setup reruns (causing
`podman ps` to display another wrapper's tag for those older containers). Setup
records these images by immutable ID, so a launch always uses the image its
release recorded. To inspect the immutable image ID of each running container
and every tag naming an image:

```bash
podman ps --format '{{.Names}}  {{.ImageID}}'
podman image inspect --format '{{.RepoTags}}' <id>
```

Tags of older releases, of earlier runs that ended before the cleanup rule
above, or of killed runs can remain. Setup does not remove them on its own,
because an image may be in use by any installation root of any wrapper on the
same Podman engine. A `setup-*` tag can be removed by hand only when no release
names it and no release records its image ID, in every installation root of
every wrapper that uses that engine. Run the commands below where the
installations and their images are: on Linux and WSL as the user who ran setup,
and on macOS and Windows inside the machine (`podman machine ssh hull`). The
glob covers the default installation roots, `~/.local/lib/<wrapper>`; add
`<root>/releases/*/setup.json` for every other root, which the `installation=`
line of its managed command names. The commands change nothing: they print the
tags that can be removed, and stop when they find no release.

```bash
(
  files=(~/.local/lib/hull-*/releases/*/setup.json)   # add the other roots here
  [[ -f ${files[0]} ]] || { echo 'No setup.json found: run this where setup installed the wrappers.' >&2; exit 1; }
  keep=$(grep -hoE '"(image|image_id|proxy_image|engine_image|toolchain_image)": "[^"]+"' "${files[@]}" \
      | cut -d'"' -f4 | sed 's/^sha256://')
  podman images --format '{{.Repository}}:{{.Tag}}' | grep ':setup-' | while read -r tag; do
      id=$(podman image inspect --format '{{.Id}}' "$tag") && [[ -n $id ]] || continue
      grep -qxF -e "$tag" -e "${id#sha256:}" <<<"$keep" || printf '%s\n' "$tag"
  done
)
```

Remove each printed tag with `podman untag <tag> <tag>`. Untagging removes only
that name: an image left without names stays until `podman image rm <id>` or a
prune deletes it. Do not remove an image by ID with `podman image rm --force`,
which deletes it for every release or pre-migration installation that records it.

If rolling back across a command-path or dispatcher-protocol change, restore
the matching command/configuration as well; changing only `current` does not
recreate a retired command or adapt an older launch helper's interface.

## macOS and Windows with Podman Machine

The desktop launchers use the dedicated rootless `hull` Podman Machine
by default. Setup creates it if missing. The first wrapper invocation starts
the stopped machine, concurrent wrappers share it, and the last session stops
it. If another Podman Machine is running, stop it before using the dedicated
one. The host command and guest setup retain access to the terminal throughout.

| Host | Setup command from the checkout | Host sandbox data root |
| --- | --- | --- |
| macOS | `./hull-amber.sh --hull-setup` | `~/.config/hull` |
| Windows | `.\hull-amber.ps1 --hull-setup` | `%USERPROFILE%\.config\hull` |

In shared mode, `hull-amber/config/` under that root is mounted at
`/hull-home/.claude`. The isolated mode mounts `hull-amber/state/`
at `/hull-home`. Mirror profiles live under `shared/`. OpenSpec is not a shared
directory: the separately registered `openspec-toolchain` kit keeps its state
under `shared/.config/hull-toolchain-state/openspec/` (below
`~/.config/hull-toolchain-state/openspec/` on native Linux). The host
also stores portable, non-secret setup defaults in
`hull-amber/preferences.json` and normalized toolchain recipes in
`shared/toolchains/`. macOS shares the data through `virtiofs` at the
same absolute path. Windows verifies the user-only NTFS ACL and path before
mapping the directory into WSL through `drvfs`.

The release, qualification reports, images, extracted toolchains and toolchain
OCI store live on the machine's native Linux storage. After recreating the
machine, rerun setup to prepare these assets and reuse the host preferences,
configuration and mirror profiles. Setup offers to restore missing saved
toolchains after activation.

### Windows setup and install

Use an LF checkout on a Windows drive and run setup in an interactive
PowerShell terminal. The Windows entry discovers the machine's WSL
distribution and non-root user through Podman. Set
`HULL_AMBER_WINDOWS_MACHINE` to select another machine,
`HULL_AMBER_WSL_DISTRO` or `HULL_AMBER_WSL_USER` for an
explicit guest selection, and `HULL_AMBER_WSL_INSTALLATION` for
a custom native Linux installation path. WSL manages VM resources and drives.

Setup and launch run inside the machine's systemd namespaces with its rootless
Podman service. If a distribution started through `wsl.exe` alone lacks its
user runtime directory, terminate that distribution with
`wsl --terminate <distro>` and retry through the wrapper. The machine's
Linux user needs passwordless `sudo` to enter those namespaces.

`--hull-install` copies the required files to
`%LOCALAPPDATA%\Programs\hull-amber`, adds it to the user
`PATH` and runs basic setup from that copy. The installed command also
accepts `--hull-advanced-setup`. Start `hull-amber` from a
project in a new PowerShell terminal. If you postponed account login, run
`hull-amber auth login --claudeai`. For the API method, set
`$env:ANTHROPIC_API_KEY` before invoking the managed command.

See [the Windows guide](windows.md) for setup, machine selection, host CA
import, and ACL diagnostics. See [the macOS guide](macos.md) for Apple Silicon
requirements, machine resources and volume sharing.

## Readiness and authentication

Setup smoke-checks the actual installed wrapper with the selected state, network
and CA settings, without credentials in its environment or a model request. It
checks the Claude executable; restricted smoke also exercises enforced Unix
socket denial, direct egress denial, own-loopback/pair compatibility and, for
provider mode, the confined proxy deny path. ABI query success alone is not
accepted. Failure prevents activation and returns nonzero.

When the smoke launch fails, or does not confirm readiness, setup prints the
last lines of the wrapper's standard error, labeled `hull-amber: smoke:`,
before `setup incomplete`. For example, a wrapper refusal of a state directory
appears there. The excerpt holds at most 5 non-empty lines of at most 2048
characters, with control characters removed. A successful smoke prints none of
it, so routine wrapper notices stay hidden.

Completion distinguishes:

| Result | Meaning |
| --- | --- |
| `Sandbox: ready`, authentication pending | Installation/smoke passed; login/key configuration still needs user action. Setup returns zero. |
| `Sandbox: ready`, account login verified | Claude login succeeded through this sandbox; no model request was tested. |
| `Sandbox: ready`, authentication not applicable | Offline sandbox is usable without provider authentication. |
| setup incomplete | A prerequisite/preparation/smoke step failed. Setup returns nonzero and leaves the last activated release selected. |

Account users can reuse shared state or accept optional
`auth login --claudeai` in the selected fresh isolated sandbox. Claude displays
the login flow directly and owns credential persistence; setup never captures
codes, credential-bearing URLs or tokens. Login cancellation/failure leaves a
ready sandbox with authentication pending. To log in later:

```bash
"$HOME/.local/bin/hull-amber" auth login --claudeai
```

API setup does not collect or save an API key. Provider launches with the
`anthropic-api` profile forward `ANTHROPIC_API_KEY` by name; the
`anthropic-account` profile never receives it. Supply that variable through
your normal private secret mechanism when launching. Unrestricted sessions
forward no API key unless `HULL_AMBER_ENV_VARS=ANTHROPIC_API_KEY` lists it.
Setup performs no paid model request. Shell/version smoke, account login and
authenticated model-response evidence remain separate.

The wrapper reclassifies Podman 4.3's successful `Should restart: false` message
as informational (`INFO[...]` or `level=info`), preserving its timestamp and
message. All other stderr bytes, including actual restart-check errors, remain
unchanged; interactive prompts do not wait for a newline. The host-side adapter
is installed by setup and its owned process shares the wrapper shutdown budget.
Legacy direct unrestricted installations lacking host Python or the adapter keep
their original Podman diagnostics instead of gaining a Python prerequisite.

## Verification

Synthetic tests use fake engines, PTYs and disposable native state:

```bash
python3 -m unittest discover -s tests -p test_setup.py -v
bash tests/run-runtime.sh --setup       # container-provided Python/native storage
bash tests/run-runtime.sh --setup-runtime  # opt-in real rootless setup acceptance
bash tests/run-runtime.sh --qualification  # installed-path gate and report checks
```

Runtime checks use existing prepared images, disposable installation/state and
an existing same-host service; they do not enable user services or access real
credentials. Real systemd activation and optional real login require a user to
accept their respective setup prompts. Record unexercised variants as unavailable
in `docs/validation.md` and retain the optional status of a real API-key request.

The `container-setup` requirement coverage is:

| Requirement | Verification |
| --- | --- |
| Dedicated interactive setup invocation | PTY early-dispatch, mixed-argument/pipeline rejection and help precedence tests |
| Workflow questionnaire with explicit defaults | Default/retry/conflict PTY checks; saved-choice rerun; real provider/offline/unrestricted paths |
| Setup without a launch service offers only unrestricted networking | Probe order and user-manager unit tests; confirmed, declined and saved-offline questionnaires; real-wrapper PTY run with a failing `systemctl` |
| Optional authority requires deliberate selection | Questionnaire without delegation; separate service confirmation; saved worktree/TTY checks |
| Saved delegation preferences are migrated | Schema 2 preferences with delegation migrated by setup with a notice; managed launches refused until then |
| Installed host prerequisites only | Missing command, unsupported context/platform and strict failed/malformed engine-response tests |
| User-scoped Podman service preparation | Synthetic accepted/declined/unavailable systemd and exact-endpoint tests; real existing-service reuse |
| Reviewed setup mutations and maintenance | Declined plan has no filesystem/image mutation; scoped maintenance/environment tests |
| Protected complete installation | Native manifest copy from Windows checkout; path/ancestor/overlap/state/privacy checks |
| Installation inputs with carriage returns are refused | CRLF manifest input refused before a release exists, with the LF re-checkout command |
| Mode-specific image and guard preparation | Inspection/recipe pin/build failure/guard preflight tests; real compilation and provider/offline/unrestricted smoke |
| Persistent non-secret managed launch preferences | Schema/privacy/secret rejection, empty overrides, argv/stdin/cwd/TTY/status/signal and future-mount tests |
| Credential-preserving authentication assistance | Synthetic direct-terminal login success/failure/cancellation and absent-key cases; real login separately opt-in |
| Verified readiness with separate authentication status | Actual installed guard, proxy deny path, CA off/on, version/shell and explicit pending/not-applicable results |
| Repeatable setup with owned recovery | Lock/publication/interruption/container cleanup tests; real rerun and failed-candidate rollback |

Adversarial regression checks additionally cover managed-command relocation,
retirement failure/rollback, legacy dispatcher upgrade and writable aliases.
Timeout checks include an already-exited group leader and a descendant that
closes pipes on TERM while continuing to run. Tests use a separate Linux
subreaper to collect their own orphaned descendants without leaving zombies.
