<!-- Generated from hull-core docs/templates/README.md.tmpl. Put wrapper-specific notes in agent/readme-notes.md. -->
# hull-amber

*Hardened Unprivileged Landlock Launcher for Claude Code.*

> `hull-amber` is an independent project and is not affiliated with or endorsed by Anthropic PBC or its affiliates. Claude Code is named only to identify the software this launcher runs.

`hull-amber` runs `claude` (Claude Code) inside a read-only, rootless Podman container with restricted networking (Landlock + seccomp), local qualification, resource budgets, a shared host toolchain library, optional dependency mirroring, and a private container engine for container-based tests.

## Quick Start

Download and verify the latest release archive (`SHA256SUMS`) from GitHub Releases—or clone this repository—**outside** your project directories, then follow your platform below. Managed restricted launches qualify automatically when needed, so the first launch after a reboot can take longer.

### Linux / WSL

Prerequisites: rootless Podman, Python 3.9+, Bash, and GNU coreutils (see [docs/linux.md](docs/linux.md)).

```bash
# Make sure ~/.local/bin is on PATH (add this line to ~/.bashrc or ~/.zshrc)
export PATH="$HOME/.local/bin:$PATH"

# Run guided setup once from the checkout
cd /path/to/hull-amber
./hull-amber.sh --hull-setup

# Start a session from any project directory
cd /path/to/my-project
hull-amber
```

### macOS (Apple Silicon)

Install Podman via **Homebrew** rather than the desktop/app installer and ensure `~/.local/bin` is on your `PATH`. Stop `podman-machine-default` if it is running; `--hull-setup` automatically initializes and manages a dedicated rootless `hull` Podman Machine (4 CPUs, 8 GiB memory, 100 GiB disk, `/Users` and `/Volumes` mounted) and persists wrapper state, shared directories, toolchain state, mirror profiles, preferences, and toolchain recipes on the Mac under `~/.config/hull/` (see [docs/macos.md](docs/macos.md)):

```bash
brew update && brew install podman

# Add ~/.local/bin to ~/.zshrc (open a new terminal or export it now)
export PATH="$HOME/.local/bin:$PATH"

# Run guided setup once from a shared checkout on the Mac
cd /path/to/hull-amber
./hull-amber.sh --hull-setup

# Start a session from any shared project directory (starts/stops the machine automatically)
cd /path/to/my-project
hull-amber
```

Both setup modes ask for the Podman Machine's CPU count and memory. To change
either value on an existing machine, follow setup's manual removal guidance
and rerun setup. Removing the machine deletes its guest-resident data.

### Windows (PowerShell 5.1 / 7)

Prerequisites: `podman.exe` (Podman 6.0+ recommended for host CA import), WSL, and PowerShell script execution enabled (`RemoteSigned`). Stop `podman-machine-default` if it is running; `--hull-install` initializes and manages the shared dedicated `hull` Podman Machine automatically and persists wrapper state, shared directories, toolchain state, mirror profiles, preferences, and toolchain recipes on Windows under `%USERPROFILE%\.config\hull\` with user-only NTFS permissions (see [docs/windows.md](docs/windows.md)):

```powershell
# Install the managed command into %LOCALAPPDATA%\Programs\hull-amber and run setup
cd C:\Work\hull-amber
.\hull-amber.ps1 --hull-install

# Open a new PowerShell window, then start a session from any project folder
cd C:\Work\my-project
hull-amber
```

## Everyday Usage

| Task | Command |
| --- | --- |
| Start an interactive session in the current project | `hull-amber` |
| Run a command in the container shell | `hull-amber --hull-shell -c 'git status'` |
| Work inside a Git worktree (mounts parent directory) | `hull-amber --hull-git-worktree` |
| Add or list host toolchains | `hull-amber --hull-toolchain add <recipe.json>` / `list` |
| Add or list dependency mirror profiles | `hull-amber --hull-mirror add <profile.json>` / `list` |
| Grant this project read-only web access | `hull-amber --hull-acl add <rule>` / `list` / `remove <id>` |
| Show the session traffic log | `hull-amber --hull-netlog [--follow] [--session <n>] [--json]` |
| Inspect or prune guest cache and scratch | `hull-amber --hull-cache list` / `prune <targets...>` |
| Run basic setup or refresh after an update | `hull-amber --hull-setup` (Windows: `.\hull-amber.ps1 --hull-install`) |
| Choose networking, paths and other setup options | `hull-amber --hull-advanced-setup` |
| Show the installed product version | `hull-amber --hull-version` |
| Show all options and environment variables | `hull-amber --hull-help` |
| Show the subcommands of a management command | `hull-amber --hull-toolchain help` (also `--hull-mirror`, `--hull-acl`, `--hull-netlog`, `--hull-cache`) |

The runtime image no longer includes the OpenSpec CLI, and sessions no longer share the host's `~/.config/openspec`. To keep using OpenSpec, add the OpenSpec toolchain from the [`openspec-toolchain`](docs/toolchains.md#standalone-toolchain-repositories) kit; its configuration then persists as [toolchain state](docs/toolchains.md#toolchain-state). Copy an existing configuration by hand if you want it, into `<area>/openspec/.config/openspec/` as described by the host layout in [toolchain state](docs/toolchains.md#toolchain-state): for example `~/.config/hull-toolchain-state/openspec/.config/openspec/` on native Linux, below `${HOME}/.config/hull/shared/.config/hull-toolchain-state` on macOS and Windows Podman Machine hosts.

## Network Modes

| `HULL_AMBER_NETWORK` | Behavior |
| --- | --- |
| `provider` *(setup default)* | Restricted CONNECT proxy to the selected auth profile hosts + optional `/mirror/` |
| `offline` | No external network (`--network=none` + Landlock/seccomp guard); loopback only |
| `mirror` | Restricted read-only access to operator-approved dependency mirrors without provider access |
| `unrestricted` | Explicit ordinary runtime networking (same capability drop and resource budgets) |

Restricted modes never fall back to `unrestricted` automatically.

### Authentication & allowed provider hosts

| Method | How to authenticate | Allowed hosts |
| --- | --- | --- |
| `account` | `hull-amber auth login --claudeai` | `api.anthropic.com`, `platform.claude.com` |
| `api` | export `ANTHROPIC_API_KEY` (Windows: `$env:ANTHROPIC_API_KEY`) | `api.anthropic.com` |

Remote inference sends prompts and selected context to the configured provider. Offline and mirror modes cannot reach a hosted model. See the [network contract](docs/network-contract.md#remote-inference-and-data-confidentiality).

## Claude Notes

### Running Claude Code

Arguments the wrapper does not own are forwarded to `claude` unchanged, so
`hull-amber -p "run the tests"` and `hull-amber resume --last` keep
their meaning. `hull-amber --hull-shell -c 'make test'` runs Bash
instead of Claude. A shell alias can stand in for the CLI:
`alias claude=hull-amber`.

More details are in [docs/claude.md](docs/claude.md):

- [Provider mode and Claude's own traffic](docs/claude.md#provider-mode-and-claudes-own-traffic)
- [Approval bypass](docs/claude.md#approval-bypass)
- [Toolchains and Claude](docs/claude.md#toolchains-and-claude)
- [Image](docs/claude.md#image)

## Guides

| Guide | What it covers |
| --- | --- |
| [Linux & WSL](docs/linux.md) | Rootless Podman prerequisites, `podman.socket` (with/without systemd), direct launches, troubleshooting |
| [macOS (Apple Silicon)](docs/macos.md) | Homebrew Podman, dedicated `hull` machine & auto start/stop, managed Mac command, verification |
| [Windows (PowerShell)](docs/windows.md) | Dedicated `hull` WSL machine & auto start/stop, `--hull-install` / uninstall, Host CA, toolchains, limits |
| [Toolchains & Container Tests](docs/toolchains.md) | Shared `/toolchains` library, the 10 standalone toolchain kits (OpenSpec included), custom recipes and `check`, persistent toolchain state, session container engine & nested systemd |
| [Dependency Mirrors & Host CA](docs/mirrors.md) | `--hull-mirror` profiles, `.hull-mirrors.json`, LAN/public registries, project ACLs and tunnel grants (`--hull-acl`, `hull-fetch`), traffic log and denied destinations (`--hull-netlog`), corporate TLS proxy CA trust |
| [Security, Mounts & Budgets](docs/security.md) | Workspace & Git worktree mounts, shared vs isolated state, capability drop, memory/CPU/process budgets, SELinux/AppArmor |

**Contracts & maintainers:** [Setup reference](docs/setup.md) · [Network contract](docs/network-contract.md) · [Validation record](docs/validation.md)

Shared components and user guides adopted from `hull-core` `hull-ref-22`.
