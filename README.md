# agentbox

[![License: GPL v3+](https://img.shields.io/badge/License-GPLv3%2B-blue.svg)](LICENSE)
![Platform: Linux](https://img.shields.io/badge/platform-Linux-lightgrey.svg)
![Status: early](https://img.shields.io/badge/status-early-orange.svg)
[![Docs](https://img.shields.io/badge/docs-krishnadevn.github.io%2Fagentbox-black.svg)](https://krishnadevn.github.io/agentbox/)

agentbox lets you run coding agents (Claude Code, Codex CLI, Antigravity CLI and
GitHub Copilot CLI) with all permission prompts turned off, without giving them your
machine. Each project gets its own sandbox. The agents can install packages, run builds
and tests, start servers and commit, but they cannot read your home folder, push to
GitHub, reach your local network, or take the whole machine down with a runaway job.

It is built from ordinary parts: rootless Podman, gVisor, nftables and systemd. There
is no daemon and no service to run; a few shell scripts set things up and start pods.

**Documentation: <https://krishnadevn.github.io/agentbox/>**

## Why

Approving every command an agent runs stops being practical once you work with agents
a lot. Letting them run freely on the machine that holds your SSH keys, your other
projects and your network is not an option either. agentbox keeps the convenience
(your terminal, your subscription logins, agents that just get on with it) and moves
the risk into a sandbox per project. Agents commit; you review and push from your own
repository. [Read more](https://krishnadevn.github.io/agentbox/).

> [!WARNING]
> **agentbox is developed with the help of coding agents, and comes with no guarantees.**
> I use it every day on my own machines, every change is reviewed by me before it is
> committed, and the check suite tests the safety-critical parts. Still, it is young,
> it is tested on few systems (Arch-based Linux with Podman 6 so far), and a sandbox
> tool that is wrong can give you a false sense of safety. Read the code before you
> trust it (it is a few shell scripts and small Python helpers, written to be read),
> run `scripts/agentbox-check.sh` on your machine, and read
> "[What agentbox does not protect](https://krishnadevn.github.io/agentbox/how-it-works/#what-agentbox-does-not-protect)".
> You are responsible for what you run with it. See also the [License](#license):
> the software is provided without any warranty.

## Is agentbox right for you?

You may not need it. [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) (a
microVM per agent session, on macOS, Windows and Linux) and
[NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell) (deny-by-default network and
credential policy) are well-supported, cross-platform tools from large companies. If
you want the strongest boundary with the least setup, start with Docker Sandboxes.

agentbox is Linux only and made by one person. It is for you if you also want
read-only folders per project (datasets, references, another project's code), your
own context in layers (all projects, a folder of projects, one project, private notes
and skills), your own image layers built from plain files that you can pin for
reproducible builds, per-project settings, your subscription logins, and a code base
small enough to read.
[More on the alternatives](https://krishnadevn.github.io/agentbox/alternatives/).

## Quick start

Here is the short version; the
[getting started guide](https://krishnadevn.github.io/agentbox/getting-started/) walks
you through each step. You need Linux with cgroup v2, unprivileged user namespaces and
a systemd user session. The prep script installs the rest on Arch-based systems and
tells you what is missing elsewhere.

1. Get agentbox and prepare your system:
   ```
   git clone https://github.com/KrishnadevN/agentbox ~/.agentbox
   git -C ~/.agentbox checkout v0.2.0              # a release; skip for the latest main
   ~/.agentbox/scripts/agentbox-prep.sh --dry-run # shows what it would change
   ~/.agentbox/scripts/agentbox-prep.sh           # asks for sudo where needed
   ```
   If it says "delegation changed", log out completely, log in again, and run
   `~/.agentbox/scripts/agentbox-prep.sh` once more.
2. Set up your shell. Fish is done for you; for bash or zsh, add
   `source ~/.agentbox/shell/agentbox.bash` (or `agentbox.zsh`) to your rc file. Then
   open a new terminal.
3. Build the images, install the agent CLIs, and check that everything says PASS:
   ```
   agentbox-build
   agentbox-update-tools
   ~/.agentbox/scripts/agentbox-check.sh
   ```
4. Start an agent in any repository in `~/Projects`, and later bring its commits home:
   ```
   agentbox website claude      # Claude Code in the sandbox, no permission prompts
   agentbox website fetch       # its commits appear as agent/* branches for you to review
   ```

Next: [log in](https://krishnadevn.github.io/agentbox/logins/) and learn the
[daily workflow](https://krishnadevn.github.io/agentbox/daily-workflow/).

## Documentation

- [Why agentbox](https://krishnadevn.github.io/agentbox/): convenient, but much safer
- [Getting started](https://krishnadevn.github.io/agentbox/getting-started/) ·
  [Daily workflow](https://krishnadevn.github.io/agentbox/daily-workflow/) ·
  [Inside the containers](https://krishnadevn.github.io/agentbox/containers/) ·
  [Logins](https://krishnadevn.github.io/agentbox/logins/)
- [Projects](https://krishnadevn.github.io/agentbox/projects/) ·
  [Agent instructions](https://krishnadevn.github.io/agentbox/instructions/) ·
  [Image layers](https://krishnadevn.github.io/agentbox/images/) ·
  [Configuration](https://krishnadevn.github.io/agentbox/configuration/)
- [How it works](https://krishnadevn.github.io/agentbox/how-it-works/) ·
  [FAQ](https://krishnadevn.github.io/agentbox/faq/) ·
  [Troubleshooting](https://krishnadevn.github.io/agentbox/troubleshooting/) ·
  [Maintenance](https://krishnadevn.github.io/agentbox/maintenance/)
- [Developing agentbox](https://krishnadevn.github.io/agentbox/developing/) ·
  [AGENTS.md](AGENTS.md) · [Roadmap](docs/ROADMAP.md) · [Changelog](CHANGELOG.md)

## Contributing

Bug reports and focused pull requests are welcome; please keep agentbox small. Read
[Developing agentbox](https://krishnadevn.github.io/agentbox/developing/) first.
Security problems go through private reporting, see [SECURITY.md](SECURITY.md).

## License

agentbox is free software: you can redistribute it and/or modify it under the terms of
the GNU General Public License as published by the Free Software Foundation, either
version 3 of the License, or (at your option) any later version. See [LICENSE](LICENSE).

It drives other programs (Podman, gVisor, nftables, systemd, the agent CLIs) but does not
include or redistribute them; each keeps its own license.
