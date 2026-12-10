# Why agentbox

Coding agents such as Claude Code, Codex CLI, Antigravity CLI and GitHub Copilot CLI
work best when you let them run on their own: no "may I run this command?" every few
seconds. But turning the prompts off on your own computer means trusting an agent
with everything your user account can touch: your SSH keys, your other projects, your
home network.

**agentbox gives you the first without the second.** Each project gets its own sandbox.
Inside it, agents work just as freely as they would on your machine. Outside it, your
machine stays yours.

!!! warning "Please read this first"
    **agentbox is developed with the help of coding agents, and comes with no
    guarantees.** I use it every day on my own machines, I review every change before it
    is committed, and the check suite tests the safety-critical parts. Still, it is
    young, it is tested on few systems (Arch-based Linux with Podman 6 so far), and a
    sandbox tool that is wrong can give you a false sense of safety. Read the code before
    you trust it (it is a few shell scripts and small Python helpers, written to be
    read), run `scripts/agentbox-check.sh` on your machine, and read
    [what agentbox does not protect](how-it-works.md#what-agentbox-does-not-protect).
    You are responsible for what you run with it. The software is provided without any
    warranty ([license](https://github.com/KrishnadevN/agentbox/blob/main/LICENSE)).

## Is agentbox right for you?

You may not need it. Well-supported tools from large companies do the same job and run
on more platforms:

- **[Docker Sandboxes](https://docs.docker.com/ai/sandboxes/)** runs each agent session
  in its own microVM, on macOS, Windows and Linux. If you want the strongest boundary
  with the least setup, start there.
- **[NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell)** focuses on deny-by-default
  network and credential policy, built around API keys.

agentbox is Linux only and made by one person. It is for you if you want, beyond the
sandbox itself:

- **Read-only folders:** show agents datasets, references or another project's code,
  per project, without letting them change anything.
- **Your own context, in layers:** instructions for all projects, for a folder of
  projects, for one project, plus private notes and skills that never land in the
  repository.
- **Your own images:** layers built from plain files (packages, files, a setup
  script) that you can read, extend and pin for reproducible builds.
- **Per-project settings** for image, agents, ports, resources and runtime.
- **Your subscription logins**, no account with a sandbox provider, no KVM, and a code
  base small enough to read.

The [alternatives page](alternatives.md) compares them in more detail.

## Almost as convenient as running agents directly

Most of your day stays the same:

- **Your terminal, your agents.** You type `agentbox website claude` instead of `claude`
  and get the same Claude Code, with permission prompts turned off.
- **Your subscriptions.** You log in with your normal Claude, ChatGPT, Google or
  Copilot account. No API keys needed.
- **Real work inside.** Agents install packages, run builds, tests and long
  simulations, start web servers you can open in your browser, and commit to git.
- **Your project, your settings.** Each project can pick its own image, agents,
  datasets, ports and instructions, and keeps its own conversations and history.
- **Nothing to run in the background.** No daemon, no service, no account. A few shell
  scripts start a pod when you ask for one.

What changes is one small habit: **agents commit, you push.** Their commits arrive in
your own repository as `agent/*` branches with one command. You read them, take what you
like, and push it yourself. The [daily workflow](daily-workflow.md) shows how.

## But much safer

Here is what agentbox does, and right next to each promise, where it stops:

| agentbox… | …but keep in mind |
|---|---|
| **keeps your home folder outside the sandbox.** Agents see the project's copy, their own login and settings for this project, shared package caches, and nothing else, unless you add it. | Any folder you show them (a dataset, another project) or value you pass them can be read in full, secrets included. |
| **withholds your git credentials.** Your SSH keys, tokens and credential helpers never enter the sandbox, so agents cannot push. | If you hand an agent a credential yourself, it can use it. |
| **blocks your local network.** Your LAN, your Tailscale tailnet, services on your own machine and outgoing SSH are out of reach. | The public internet stays open, so an agent can send anything it can read to a website. |
| **runs agents on gVisor**, a kernel written in user space, so most kernel exploits never reach your real kernel. | A project you switch to plain containers (`crun`) gives up this layer. |
| **caps RAM and CPU** of all agents together, so a runaway job cannot freeze your desktop. | The cap is for everyone together; one busy project can still slow down the others. |
| **keeps projects apart.** Conversations, logins and private notes of one project are invisible in another. | Package caches (uv, npm, pnpm) are shared between projects. Use lockfiles. |

In short: agents work in a separate copy of your project. Your own repository only gets
what you fetch and merge yourself. (agentbox adds one git remote to it, `agent`,
pointing at that copy.)

## How it fits together

Your repository stays where it is, for example `~/Projects/website`. agentbox makes a
copy for the agents and starts a pod for it:

![Your repository, the agents' copy, and the pod with one container per agent plus dev](diagrams/overview.svg#only-light)
![Your repository, the agents' copy, and the pod with one container per agent plus dev](diagrams/overview-dark.svg#only-dark)

<small>The paths are the defaults; you can [choose other locations](configuration.md#folder-locations).</small>

It is built from ordinary parts: rootless Podman, gVisor, nftables and systemd. The
details are in [How it works](how-it-works.md).

## Why I built this

I do research and write a lot of code with agents: Python packages, simulations that
run for days, LaTeX manuscripts, a website. Approving every command by hand stopped
being practical, but letting an agent run freely on the machine that holds my SSH keys,
my papers and my lab's network was not an option either.

I wanted something that fit the way I already work: agents in the terminal, one tmux
window each, on a laptop and on a workstation that run different Linux distributions
(an Arch-based one and Fedora Atomic). I wanted to keep using my subscription logins,
read every line of the tool that guards my machine, and have each project carry its
own settings: which image, which datasets, which ports, which agents. That combination
didn't exist, so agentbox is my answer to it: shell scripts around Podman and gVisor,
plus the project automation I kept doing by hand.

If you work in a similar way, it may suit you too.

## Where next

- New here? [Install agentbox and start your first project](getting-started.md).
- Want the daily routine? [Daily workflow](daily-workflow.md).
- Want to know exactly what is isolated? [How it works](how-it-works.md).
