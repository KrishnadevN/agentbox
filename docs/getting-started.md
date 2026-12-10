# Getting started

This page takes you from nothing to an agent working in your first project. It takes
about half an hour, most of it waiting for downloads.

## What you need

- Linux with cgroup v2, unprivileged user namespaces and a systemd user session (most
  current desktop distributions have all three).
- A git repository in `~/Projects` with at least one commit.
- An account for at least one agent: Claude, ChatGPT (Codex), Google (Antigravity) or
  GitHub Copilot.

The prep script installs the rest on Arch-based systems: Podman ≥ 5, passt, nftables,
Python ≥ 3.11, git, tmux and gVisor. On other distributions it tells you what is
missing. Support for more distributions is welcome.

## Install

??? tip "Other locations (optional)"
    agentbox works from wherever you clone it; `~/.agentbox` below is only a suggestion.
    Your repositories (`~/Projects`), the agents' copies, your context folder and more
    can live elsewhere too: set the variables listed under
    [Folder locations](configuration.md#folder-locations) in your shell's startup file
    **before your first project**, so that every agentbox command sees them.

**1. Get agentbox and prepare your system.**

```
git clone https://github.com/KrishnadevN/agentbox ~/.agentbox
git -C ~/.agentbox checkout v0.2.0-beta.1          # a release; skip for the latest main
~/.agentbox/scripts/agentbox-prep.sh --dry-run    # shows what it would change
~/.agentbox/scripts/agentbox-prep.sh              # asks for sudo where needed
```

If the script says "delegation changed", log out completely, log in again, and run
`~/.agentbox/scripts/agentbox-prep.sh` once more.

**2. Set up your shell.** The prep script links the fish version automatically. For
bash or zsh, add one line to your rc file (agentbox never edits it for you):

```
source ~/.agentbox/shell/agentbox.bash     # in ~/.bashrc
source ~/.agentbox/shell/agentbox.zsh      # in ~/.zshrc, after compinit
```

This puts the commands on your PATH, completes project names from any folder, and turns
off git inside `~/.agents-projects` (the [daily workflow](daily-workflow.md#keep-out-of-the-agents-copy)
explains why). Open a new terminal so it takes effect.

**3. Build the images and install the agent CLIs.**

```
agentbox-build            # takes a few minutes the first time
agentbox-update-tools
```

**4. Run the checks.** Everything should say PASS:

```
~/.agentbox/scripts/agentbox-check.sh
~/.agentbox/scripts/agentbox-check.sh --runtime crun
```

!!! note "An OOM killer message during the checks is expected"
    One check fills a sandbox's memory on purpose to prove the cap works. Your system
    may report that the OOM killer stopped some processes; those are the test's.

### LaTeX (optional)

For writing projects, `scripts/agentbox-install-texlive.sh` installs TeX Live from TUG
once. Your host and the containers share that single copy. Afterwards, set `tex_root`
in your [host file](configuration.md#files-and-merge-order) and use the `docs`
[image](images.md).

## Your first project

Any git repository in `~/Projects` works, also in subfolders up to four levels deep.
The project's name is the folder name of the repository. (The rules are on
[Projects](projects.md).) Start an agent:

```
agentbox website claude
```

The first time, this creates the agents' copy, starts the pod, and opens Claude Code in
its container. Log in as shown on [Logins](logins.md); you do this once per agent and
project.

!!! tip "Create a project file"
    Without one, agentbox uses the defaults and warns you. Copy
    `~/.agentbox/examples/projects/python-package.toml` (or another example) to
    `~/.config/agentbox/projects/website.toml` and adjust it. See
    [Configuration](configuration.md).

### Everyday commands

| What you want | Command |
|---|---|
| Start an agent | `agentbox website claude` (or `codex`, `agy`, `copilot`) |
| A shell without any logins | `agentbox website` or `agentbox website shell` |
| A shell in an agent's container | `agentbox website shell claude` |
| Use plain containers this time | `agentbox website claude --runtime crun` |
| Show a dataset to the agents (read-only, this run) | `agentbox website claude --ro ~/Data/survey` |
| Limit this project | `agentbox website claude --mem 32G --cpus 8` |
| Start without updating the agent CLIs | `agentbox website claude --no-update` |
| See what the network rules refused | `agentbox website blocked` |
| Apply changed settings | `agentbox website restart` |
| Show the containers and the resource slice | `agentbox website status` |
| Stop it (files and logins stay) | `agentbox website down` |
| Stop everything | `agentbox down-all` |
| List projects and pods (a tree by folder) | `agentbox list` |
| Only one folder, or one tag | `agentbox list research`, `agentbox list --tag paper` |
| Rename a project | see [Moving and renaming](projects.md#moving-and-renaming) |
| Help | `agentbox -h`, `agentbox --version` |

What you find inside each container, and how to look around yourself, is on
[Inside the containers](containers.md).

!!! tip "Long jobs: start tmux first"
    Agents keep running when you close the terminal only if you started them inside
    tmux (or similar) on the host. Start tmux, run the agent, and detach with
    ++ctrl+b++ ++d++.

### Viewing a website

1. List the port in the project file: `publish = ["5173"]`.
2. Start the dev server in the dev container (`agentbox website`) with
   `--host 0.0.0.0`.
3. Open `http://127.0.0.1:5173` on your machine.

Ports are always bound to 127.0.0.1, never to your network. To share a page with other
machines, put something you control in front of it, such as `tailscale serve`.

!!! tip "The dev server doesn't reload?"
    Set `dev_runtime = "crun"` in the project file. Separate gVisor sandboxes don't see
    each other's file changes.

## Where next

- [Daily workflow](daily-workflow.md): bringing agent commits into your repository.
- [Agent instructions](instructions.md): telling agents how you like to work.
