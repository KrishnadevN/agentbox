# How it works

This page explains what agentbox isolates and how, and, just as important, what it
does not protect. It is written for users; the rules for people changing agentbox are in
[`AGENTS.md`](https://github.com/KrishnadevN/agentbox/blob/main/AGENTS.md).

## The parts

agentbox is built from ordinary Linux parts, with no daemon of its own:

- **Rootless Podman** runs the containers as your own user, never as root.
- **gVisor** (`runsc`) gives each container its own kernel, written in user space.
- **nftables** rules in each pod's network namespace decide where traffic may go.
- **A systemd slice** (`agents.slice`) caps RAM, CPU and processes of all sandboxes.

A few shell scripts and small Python helpers tie these together. You can read all of
them in an afternoon.

## Two copies of your project

Your repository stays where it is, for example `~/Projects/website`. In it, agentbox
only runs git: once to add a remote called `agent`, and when you run `fetch` and
`sync`. For the agents, it makes a copy:

![Your repository, the agents' copy, and the pod with one container per agent plus dev](diagrams/overview.svg#only-light)
![Your repository, the agents' copy, and the pod with one container per agent plus dev](diagrams/overview-dark.svg#only-dark)

<small>The paths are the defaults; you can [choose other locations](configuration.md#folder-locations).</small>

`sync` pushes your branches to a small bridge repository that agents see read-only as
`upstream`. `fetch` brings their commits into your repository as `agent/*` branches.
Fetching runs nothing from the agents' copy, so it is safe.

## What the sandbox allows

**Kernel.** Agents run on gVisor, a kernel written in user space. Most kernel exploits
do not reach your real kernel. You can switch a project to plain containers (`crun`)
when gVisor is too slow or incompatible; it then shares your kernel like any container.

**Files.** Only the project copy, the folders you list as read-only, the agent's own
config folder for this project, and shared package caches. No home folder, no SSH
keys, no keyring, no Podman socket, no desktop session. The image itself is read-only.
The full list is on [Inside the containers](containers.md#what-you-find-there).

**Network.** The public internet works. Blocked: your LAN (`10.0.0.0/8`,
`172.16.0.0/12`, `192.168.0.0/16`), your Tailscale tailnet (`100.64.0.0/10`), services
on your machine's localhost, link-local addresses, private IPv6 ranges, and outgoing SSH
(port 22) everywhere. Name lookups go through your host's own resolver (via Podman's
DNS forwarder), so DNS works on networks that block outside DNS servers; agents can
look up internal names, but not connect to them. The rules live in the pod's network
namespace and agents have no permission to change them. `agentbox <project> blocked`
shows what they refused.

**Git.** Agents commit as you (your global git name and email). agentbox passes none of
your git credentials (SSH keys, tokens, credential helpers) into the sandbox, so they
cannot push; you review and push from your own repository. Anything you hand them
yourself, a read-only folder or an `env` value, is readable in full, secrets included.

**Logins.** Each agent's container holds only its own login, and that login belongs to
one project. The `dev` container has none. See [Logins](logins.md).

**Resources.** All agents together get your RAM and CPUs minus a reserve that you set,
so your desktop stays usable. Memory is throttled near the cap and processes are killed
at the cap; there is no swap. Thread variables (OpenMP, BLAS, numba) follow the limit.

**Privileges.** Inside the container, agents are `root`, which maps to your own user on
the host, with all capabilities dropped and no way to gain new ones.

**Ports.** Published ports bind to `127.0.0.1` only, never to your network.

## What your machine trusts, and what it doesn't

agentbox draws one line:

- **Trusted:** what you create yourself: the layout of `~/Projects`, your git and shell
  configuration, and `~/.config/agentbox`. Agents cannot write to any of these.
- **Untrusted:** everything agents can write: the agents' copies in
  `~/.agents-projects`, their home and login folders, the private project folders in
  `~/.agents-context/projects`, and the contents of your repositories (agent commits
  reach them through your merges).

On the host, agentbox never runs, sources or pastes anything agents wrote. File work in
the untrusted folders happens inside a container. A repository's
`.agentbox-hint.toml` can only make its sandbox stricter. That is also why you should
[stay out of the agents' copy](daily-workflow.md#keep-out-of-the-agents-copy) with git
and git-aware editors.

## What agentbox does not protect

Please read this before you hand an agent anything important.

- **Leaks over the internet.** Agents can reach any public website. An agent that has
  been tricked (by a web page, a README, an issue comment) can upload the project and
  its own login token. Keep secrets out of your projects and revoke tokens if something
  looks wrong.
- **Agents trust each other.** All agents of a project share `/work`. One can change a
  script that another, or you, will run later.
- **Your own review.** Code you merge and then run on your machine runs with your full
  rights. Look closely at build files and scripts.
- **Projects you connect.** A `project:<name>` reference shows agents your whole
  repository, `.git`, `.env` and uncommitted files included. An `agents:<name>`
  reference lets one project's agents read what another project's agents wrote,
  including text meant to mislead them. A shared Claude token (`claude.env`) is
  readable in the claude container of every project that runs Claude.
- **`crun` shares your kernel.** Projects that use it give up the gVisor layer.
- **Shared caches.** uv, npm and pnpm caches are shared between projects. Use lockfiles.
- **The agent CLIs themselves** are installed with their vendors' official installers,
  in a separate container without your projects or logins. You trust their vendors as
  you would on the host.
- **gVisor networking** runs in host-network mode inside the pod's own network
  namespace, which rootless gVisor requires. The egress rules apply there.

Found a way around any of the promises above? Please report it privately, as described
in [`SECURITY.md`](https://github.com/KrishnadevN/agentbox/blob/main/SECURITY.md).

## Checking it yourself

`scripts/agentbox-check.sh` tests the safety-critical parts on your machine: that the
home folder is invisible, the network rules hold, the caps apply, git cannot push, and
projects cannot see each other. Run it after installing and after system updates that
touch the kernel, Podman, passt, systemd or gVisor, with both runtimes:

```
~/.agentbox/scripts/agentbox-check.sh
~/.agentbox/scripts/agentbox-check.sh --runtime crun
```
