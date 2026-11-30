# work dotfiles

Supported OS:
- Arch Linux
- Ubuntu LTS (Ona/Gitpod-focused)

## Usage

### Install

This playbook includes a custom shell script located at `bin/dotfiles`. After the first run, it is
available as `dotfiles` via `~/.local/bin/dotfiles` and can be run multiple times while making sure any
Ansible dependencies are installed and updated.

`bin/dotfiles` detects the distro and installs the required dependencies for Arch or Ubuntu.

This repo is work-VM-first for Ona/Gitpod-style Ubuntu workspaces. The default target user is
`vscode`, and the normal path configures that existing workspace account instead of creating named
local users.

> [!NOTE]
> This fork does not depend on 1Password secrets for normal operation.

```bash
bash -c "$(
  curl -fsSL https://raw.githubusercontent.com/joserosas-vanta/dotfiles/main/bin/dotfiles || \
  wget -qO- https://raw.githubusercontent.com/joserosas-vanta/dotfiles/main/bin/dotfiles
)"
```

`bin/dotfiles` handles the following during install/update:

- Installs base Ubuntu dependencies needed to run the playbook
- Clones this repository into `~/.local/share/dotfiles`
- Links `dotfiles` into `~/.local/bin/dotfiles`
- Runs the playbook against `vscode` by default

If you want to run only a specific role, you can specify the following bash command:
```bash
curl -fsSL https://raw.githubusercontent.com/joserosas-vanta/dotfiles/main/bin/dotfiles | \
  bash -s -- -t zsh
```

### Update

This repository is continuously updated with new features and settings which become available to
you when updating.

To update your environment run the `dotfiles` command in your shell:

```bash
dotfiles
```

This will handle the following tasks:

- Verify Ansible is up-to-date
- Clone this repository locally to `~/.local/share/dotfiles`
- Run this playbook with the values in `group_vars/all.yml`

This `dotfiles` command is available after the first run via `~/.local/bin/dotfiles`, allowing
you to call `dotfiles` from anywhere.

Any flags or arguments you pass to the `dotfiles` command are passed as-is to the
`ansible-playbook` command.

To target a different account, pass `-u <user>`.

For example: running the `zsh` role with verbosity
```bash
dotfiles -t zsh -vvv
```

As an added bonus, the tags have tab completion!
```bash
dotfiles -t <tab><tab>
dotfiles -t t<tab>
dotfiles -t ne<tab>
```

### Claude Code and package updates

The Nix role owns package configuration. Claude Code uses a separate `nixos-unstable`
input, pinned by the deployed `~/.config/home-manager/flake.lock`. Other packages and
Home Manager remain on the configured stable release (currently 25.11). Flake inputs use
shallow HTTPS Git transport, and activation runs the locked Home Manager package from the
local flake, avoiding GitHub's unauthenticated REST API quota. Claude Code is required: a
missing package fails evaluation instead of silently omitting installation.

Deploy the new templates before refreshing packages, as the target user (default `vscode`):

```bash
dotfiles -t nix
dotfiles -t update
```

`update` is opt-in, never part of a normal `dotfiles` run. It:

- Rejects unsupported platforms and incomplete detected Nix/Home Manager configurations
  before upgrading packages.
- Updates only Nix packages; it never invokes apt or pacman on Ubuntu or Arch.
  This replaces the earlier OS-plus-Nix behavior; manage OS upgrades separately.
- Refreshes all deployed flake inputs within their configured branches, including Claude Code,
  then activates Home Manager. It does not deploy templates or change stable release pins.
- Reports a no-op when no Nix installation is detected; run `dotfiles -t nix` first.
- Upgrades the Rex binary to the latest release with the official installer, before the
  Nix steps. It never stops or restarts the Rex server: a running server keeps its old
  version and sessions until it next starts, and the role reports when a restart is
  pending. Stopping the server to switch now ends its sessions. Skipped if Rex is absent.
  A failed Rex download or install stops the run before the Nix update.
- Preserves this fork's single-user, daemon, and root-runner behavior. Root-runner lock
  updates restore the target user's ownership even when the Nix command fails.

Failures stop later steps, but updates are not transactional: lock changes
can persist if activation fails. Before updating, the operator should save the deployed lock
and record the current Home Manager generation (`home-manager generations`). On failure,
stop and inspect the error; restore the saved lock and activate the previous generation
before retrying if necessary. OS packages are not modified by this role.
No automatic rollback is performed. First run on a disposable work VM before wider use.

Unlike upstream, this port does not include the release-reminder network lookup or the
26.05 release upgrade. Reverting the Claude source change requires restoring both templates
and reapplying the Nix role; do not restore only one template.

Offline regression checks (Python requires Jinja2 and PyYAML; Ansible and Nix must be on PATH):

```bash
python3 -m unittest discover -s tests -v
```

Tests use stub package sets and simulated upgrades; they do not install packages or validate
real package builds or activation rollback.

## Upstream Drift Workflow

This repository is a fork and **must** be kept intentionally aware of drift from
`sillypoise/sp-dotfiles`.

Before or after any non-trivial role/config change (especially `pi`, `zsh`, `nix`, or
`media-tools`), run a drift check and update the tracker:

```bash
cd ~/.local/share/dotfiles
git fetch upstream
git rev-list --left-right --count main...upstream/main
git log --oneline --no-merges main..upstream/main
```

Then record decisions in `docs/upstream-drift.md`:

- add new upstream commits that are candidates for porting
- mark items as `planned`, `ported`, or `skipped`
- include a short rationale for each decision

## Pi Guides

The `pi` role owns pi installation and the global pi baseline. Binary discovery uses Git release
tags and the release `SHA256SUMS` file, avoiding GitHub's low unauthenticated REST API quota.

Current distribution model:

- pi itself is installed globally
- `~/.pi/agent/settings.json` is managed by the `pi` role
- the global settings baseline currently comes from:
  - `pi_default_provider`
  - `pi_default_model`
  - `pi_default_thinking_level`
  - `pi_enabled_models`
  - `pi_extra_packages`
  - `pi_managed_source_packages` (a pinned `pi-claude-bridge` checkout)
- optional global registration of the work `pi-guides` package is controlled by:
  - `pi_guides_enable_global`
  - `pi_guides_source`
- when global guides are enabled, the role manages both:
  - shared system prompt additions in `~/.pi/agent/APPEND_SYSTEM.md`
  - declared global settings in `~/.pi/agent/settings.json`
  - the local checkout state under `{{ host_user_home }}/pi-guides`

The managed local checkout currently uses:

- repo: `https://github.com/joserosas-vanta/vpi-guides.git`
- ref: the newest semantic `vX.Y.Z` release tag
- offline fallback: retain an already-installed release; fail on a fresh machine with no resolvable release

Managed source packages are checked out at explicit commit SHAs. The role uses an existing `npm`
or, when necessary, installs Node LTS through the Nix-managed Volta binary before installing
package dependencies.

Recommended usage:

- run `dotfiles -t pi` to install or update pi plus the managed local guides checkout
- use `/guide-init --no-settings` in repos when the package is already available globally
- commit `.pi/guides.json` in repos that should activate a specific guide profile
- use `/guide-init --dev` for local package testing; `PI_GUIDES_DEV_SOURCE` defaults to `$HOME/pi-guides`

Important nuance:

- global package install makes guide tooling available everywhere
- guides only become active in a repo when that repo has `.pi/guides.json`
- git in `/workspaces/*` repos is configured to ignore `.pi/` directories by default

## Default Roles

This fork currently runs the following roles by default:

- `bash`
- `zsh`
- `nix`
- `git` (`gh` CLI and config only)
- `c`
- `nvim`
- `opencode`
- `pi`
- `zellij`
- `rex`
- `slack-vanta`
- `gsync`
- `buildkite-cli`
- `btop`

The following additional roles are opt-in and are not part of the default work-VM path:

- `bootstrap` (base distro packages)
- `users`
- `ssh`
- `openssh`
- `ufw`
- `tailscale`
- `media-tools`
- `volta`

The repo no longer creates the old named personal users during bootstrap.

## Rex remote sessions

The default `rex` role installs the current Rex release using the official tarball
installer (no version pin or system services) and starts a personal server as
`host_user`. Zellij remains installed. Run it separately with `dotfiles -t rex`.
Ensure `host_user` is your actual workspace account; use `dotfiles -u <user> -t rex`
if the default `vscode` account is not appropriate.

The server listens on `127.0.0.1:7297` (`rex_port`) and uses the private socket
`~/.local/state/rex/run/server.sock`. For local administration:

```sh
rex -S "$HOME/.local/state/rex/run/server.sock" server status
```

From your Mac, an example tunnel for ws1 is:

```sh
ssh -N -L 127.0.0.1:17297:127.0.0.1:7297 ws1.gitpod.environment
```

Then use **Add Remote Host…** in Rex with `http://127.0.0.1:17297`.
This SSH command also applies the existing app/database forwards in your SSH config;
close conflicting connections first. Use a different local Rex port for each slot.
The role does not modify Mac SSH configuration or register a Tailscale device.

**Security:** HTTP requires `--allow-anonymous`: any process able to reach either
loopback endpoint has full access to the workspace account through Rex. Use only
on trusted, appropriately isolated machines. Never publish this listener through
Ona's public port forwarding or bind it to all interfaces.

Reruns skip installation when `/usr/local/bin/rex` exists and do not restart an
active server. Thus releases are unpinned but are not automatically upgraded on
every playbook run. Review and rerun the official installer explicitly to upgrade.
Changes to `rex_port` require a deliberate server stop/start, which ends sessions.
The role starts the server now, not at boot: rerun it after a workspace restart.
SSH disconnects should leave sessions alive; machine shutdown/replacement does not.
Verify disconnect/reconnect on one workspace before relying on it for long jobs.

### Opt-in Ona keep-alive

The Rex role also installs `/usr/local/bin/ona-rex-keepalive` (Python 3, Linux).
Installation alone does **not** disable Ona idle shutdown or register a preference.
The helper requires an available, authenticated `ona` CLI on the remote machine.

From the Mac, with the updated local Ona wrappers:

```sh
owrex ws4 --keep-alive  # connect/start Rex, then opt in
owkeep ws4             # equivalent convenience command
owkeep ws4 --status    # show preference and watcher process state
owkeep ws4 --stop      # disable keep-alive without stopping Rex
```

The watcher runs remotely, detached from SSH, and watches the Rex server PID using
Ona's supported `environment keep-alive` command. Closing the Mac does not stop it.
`owrex ws4` restores the watcher only if this machine has previously opted in.
`owrex ws4 --stop` stops only the Mac tunnel, not the watcher.
Even status/stop commands may wake a stopped machine through Ona SSH.

Remote administration (after starting Rex):

```sh
ona-rex-keepalive enable
ona-rex-keepalive ensure  # no-op unless enabled on this machine
ona-rex-keepalive status
ona-rex-keepalive stop
```

Preference, process identity, lock, and log live in `~/.local/state/rex/keepalive/`.
The helper uses a lock to avoid duplicate watchers and boot/start-time identity to
avoid signalling a reused PID. A new machine defaults to disabled, assuming its
home/state directory has not been copied from another machine. No boot service is
installed: after a restart, `owrex` restores the opted-in watcher.

**Costs and limits:** watching the long-lived Rex server can keep the machine
billable continuously. Enable only where enterprise policy permits. This prevents
idle shutdown, not manual stops or enforced runtime limits. A running watcher is
not proof that Ona accepted activity signals: check `watcher.log` for authentication
or API errors. Reconnection retries a watcher that has exited; no automatic retry
service runs while disconnected. The log is append-only; rotate it manually if needed.

## gsync (Google Docs from the Obsidian repo)

The default `gsync` role sets up the Obsidian repo's `gsync` CLI (markdown <-> Google
Docs) for agents. It skips machines without `gsync_repo` (default `/workspaces/obsidian`).

- Builds the CLI (`pnpm --filter @vanta/gsync run build:app`, about a second). gsync
  loads compiled `dist/*.js` under Node, so it fails without a build.
- Installs a `~/.local/bin/gsync` wrapper that rebuilds when a source file is newer than
  the build (after a pull), then runs the CLI.
- Installs its skills (`resolve-comments`, `pull-from-doc`) for the Obsidian project
  only: the repo's Claude Code plugin at local scope, and a Pi link at
  `.pi/skills/gsync` (loads once the project is trusted in Pi). The skills run
  `npx gsync`, which outside the repo resolves to an unrelated public npm package
  named `gsync`, so they are deliberately not installed globally.

The OAuth app credentials come from Ona (`/usr/local/secrets/gsync_google_oauth`).
Login is per machine: run `owgsync wsN` from the Mac. gsync requests full Google Drive
and Docs access. Mermaid diagrams render through the public kroki.io service, with the
diagram source in the image URL; keep confidential content out of mermaid blocks.

## Buildkite CLI and the Rex agent skill

- The default `buildkite-cli` role installs `bk` into `/usr/local/bin` only when it is
  missing, from the GitHub release, checksum-verified against the pinned version in
  `group_vars/all.yml` (the same pin as Obsidian's `scripts/ci/ci-tool-versions.sh`).
  Obsidian's devcontainer already installs its own pinned `bk` there; that copy is left
  alone. Auth comes from the `BUILDKITE_API_TOKEN` Ona secret.
- The `rex` role runs `rex skill setup`, which installs Rex's agent skill for Claude
  Code, Codex, OpenCode and Pi, plus session hooks for Claude Code and Codex
  (`~/.claude/settings.json`, `~/.codex/hooks.json`). Claude Code may ask once to
  approve the new hook. The text comes from the `rex` binary, so upgrading Rex updates it.

## slack-vanta (Slack CLI from the Obsidian repo)

The default `slack-vanta` role links the Obsidian repo's Slack CLI onto PATH
(`~/.local/bin/slack-vanta`, the same link as the repo's `install.sh`) and links its
skill into `~/.agents/skills` (Pi) and `~/.claude/skills` (Claude Code). The links
follow the checkout, so `git pull` updates them. The role skips machines without
`slack_vanta_repo` (default `/workspaces/obsidian`).

Login is per machine and needs your browser. From the Mac, run `owslack wsN`: it
forwards port 19876 (the CLI's OAuth callback) to the machine and opens the authorize
URL locally. The token lives in `~/.config/slack-vanta/token.json` on that machine and
rotates, so it is not shared between machines. The default read-only scopes are
recommended: Slack keeps granted scopes per user, so one `--preset full` login gives
every later login, on any machine, the write scopes too.

## OpenCode

This fork installs OpenCode and writes baseline local config under
`~/.config/opencode`.

It does not auto-clone private OpenCode guides and does not configure
OpenCode server secrets/services.

To install or update OpenCode in your environment, run:

```bash
dotfiles -t opencode
```
