# Configuration

You can use agentbox without any configuration; the defaults are safe. When you want a
project to use another image, fewer agents, a dataset or a port, you write a small TOML
file. This page explains where those files go and lists every option.

## Files and merge order

Settings are read in this order. Later files win, and command-line options win over
all:

| File | What it is for |
|---|---|
| `~/.agentbox/defaults.toml` | the package defaults: don't edit, override instead |
| `~/.config/agentbox/config.toml` | your defaults for every machine and project |
| `~/.config/agentbox/hosts/<hostname>.toml` | one machine: label, GPU, reserves, `tex_root` |
| `~/.config/agentbox/groups/<folder>/.../group.toml` | every project below a folder of `~/Projects`, outermost folder first |
| `~/.config/agentbox/projects/<project>.toml` | one project: image, agents, ports, datasets |
| `.agentbox-hint.toml` in the repository | can only make things stricter (see below) |
| command-line options | this run only |

Keep only what you change in each file. A list in a later file replaces the earlier
list (lists are not merged). Tables such as `env` are combined key by key, and the later
file wins per key.

[`examples/`](https://github.com/KrishnadevN/agentbox/tree/main/examples) has a starting
point for each file, including
[`all-options.toml`](https://github.com/KrishnadevN/agentbox/blob/main/examples/projects/all-options.toml),
a project file that lists every option with its default. A project without a file uses
the defaults, and you get a warning.

!!! tip "Changed something?"
    Settings apply when the pod starts. The next `agentbox <project> <agent>` tells you
    when a running pod is out of date; `agentbox <project> restart` applies the change.

### A typical project file

```toml
# ~/.config/agentbox/projects/website.toml
[project]
profile = "web"
agents  = ["claude", "codex"]
publish = ["5173"]
dev_runtime = "crun"           # the dev server sees the agents' file changes
```

### Group files

Group files mirror the folders above a project: `~/Projects/research/Survey/Survey-paper`
reads `groups/research/group.toml`, then `groups/research/Survey/group.toml`. They take
the same keys as project files, with two exceptions:

- the machine-wide reserves (`[resources] reserve_*`, `memory_high_pct`, `tasks_max`)
  belong in the host file and are ignored there with a warning;
- `tags` is read only from the project file.

Examples: [`examples/groups/`](https://github.com/KrishnadevN/agentbox/tree/main/examples/groups).

??? note "Details: folders named `group.toml` or `group.md`"
    Only regular files are read. In the rare case that a folder in `~/Projects` is
    literally named `group.toml` or `group.md`, its parent's file of that name cannot
    exist in the mirrored tree, and agentbox treats it as absent.

### The hint file

A project repository can contain an `.agentbox-hint.toml`. Because agents can edit it,
it can only make things stricter, and only these two settings:

```toml
network = "offline"
runtime = "runsc"
```

Anything else is ignored with a warning. Mounts, ports and the runtime choice come only
from `~/.config/agentbox`.

!!! warning "Keep `~/.config/agentbox` away from agents"
    It decides what the sandbox may do, so agentbox never mounts it into a container.
    Don't add it as a read-only folder either.

## `[project]`

| Option | Default | What it does |
|---|---|---|
| `profile` | `"python"` | the image: `base`, `python`, `web`, `docs` or [your own](images.md#your-own-layers) |
| `agents` | all four | which agent containers to start: `claude`, `codex`, `agy`, `copilot`. Fewer means less RAM. |
| `dev` | `true` | the extra `dev` container with no logins |
| `dev_runtime` | `""` | runtime of the `dev` container; `""` = same as the agents. `"crun"` helps dev servers notice file changes. |
| `publish` | `[]` | ports, always bound to 127.0.0.1, e.g. `["5173", "8888:8888"]` |
| `data_ro` | `[]` | read-only folders at `/data/<name>`, e.g. `["~/Data/microscopy-2026"]` |
| `ref_ro` | `[]` | read-only folders at `/ref/<name>`; also `project:<name>` and `agents:<name>` (below) |
| `env` | `{}` | environment variables for all containers, e.g. `{ PYTHONPATH = "/ref/mypkg/src" }` |
| `mem` | `""` | a memory cap for this project, e.g. `"48G"`; `""` = only the global cap |
| `cpus` | `0` | CPU threads for this project; `0` = only the global cap |
| `tags` | `[]` | labels for `agentbox list --tag` (project file only) |

### Environment variables

`env` sets variables in every container of the project (agents and dev). agentbox's own
variables (`HOME`, `PATH`, `AGENTBOX_*`, `GIT_CONFIG_GLOBAL`, the Copilot and Claude
tokens) cannot be changed this way; such keys are ignored with a warning.

!!! warning "Values are visible"
    Every agent can read the values (so can `podman inspect`). Don't put secrets there
    that you would not give the agents.

### Other projects, read-only

Besides host folders, `ref_ro` and `data_ro` (and `--ro` on the command line) accept two
references, mounted read-only at `/ref/<name>` (`/data/<name>` in `data_ro`):

- `project:<name>`: your repository of that project, as you have it in `~/Projects`:
  the whole working tree, including `.git`, uncommitted files and ignored files such as
  `.env`.
- `agents:<name>`: that project's agent copy (`~/.agents-projects/<name>`), with
  whatever its agents have written, committed or not. Its private files
  (`/work/.agentbox` there) are not included.

!!! warning "Read-only still means readable"
    Read-only does not stop agents from reading or uploading anything in a
    `project:` reference, so don't reference a repository that holds secrets. Treat
    an `agents:` reference like anything agents write: this project's agents can read
    text placed there by the other project's agents, including text meant to mislead
    them.

For example, to work on a paper while agents in another project develop the Python
package it uses:

```toml
# ~/.config/agentbox/projects/Survey-paper.toml
[project]
ref_ro = ["agents:mypkg"]                  # or "project:mypkg" for your reviewed version
env    = { PYTHONPATH = "/ref/mypkg/src" }
```

`import mypkg` then uses the other project's current code. The mount is read-only, so
don't install the package in editable mode there, and don't write sandbox paths such as
`/ref/...` into the paper's `pyproject.toml` or `uv.lock`.

## `[runtime]`

| Option | Default | What it does |
|---|---|---|
| `default` | `"runsc"` | `runsc` (gVisor, safer) or `crun` (faster, shares the host kernel) |
| `runsc_flags` | see defaults | don't change: both flags are required for rootless gVisor |

## `[network]`

| Option | Default | What it does |
|---|---|---|
| `mode` | `"open"` | `open` (public internet; LAN, tailnet, host and SSH blocked) or `offline` (no network at all) |
| `dns` | `["169.254.1.1"]` | name servers. The default is Podman's forwarder to your host's own resolver, which works on networks that block outside DNS. Public resolvers instead: `["9.9.9.9", "1.1.1.1"]`. |

## `[resources]`

| Option | Default | Where | What it does |
|---|---|---|---|
| `reserve_mem_gib_min` | `16` | host or `config.toml` | RAM kept for your desktop, at least this many GiB … |
| `reserve_mem_pct` | `20` | host or `config.toml` | … or this % of RAM, whichever is larger |
| `reserve_threads` | `4` | host or `config.toml` | CPU threads kept free for your desktop |
| `memory_high_pct` | `90` | host or `config.toml` | throttle at this % of the cap; processes are killed at 100 % |
| `tasks_max` | `16384` | host or `config.toml` | maximum host processes and threads of all sandboxes together |
| `threads_per_job` | `0` | anywhere | OMP/BLAS/numba threads per process; `0` = all CPUs the project may use |

All agents of all projects together get your RAM and CPU threads minus the reserve.
`[project] mem` and `cpus` can limit one project further.

## `[context]`

| Option | Default | What it does |
|---|---|---|
| `project_files` | `true` | [private project files](instructions.md#private-project-files) at `/work/.agentbox` |
| `skills` | `"ro"` | shared [skills](instructions.md#skills): `ro`, `rw` or `off` |
| `instructions` | `[]` | [instruction modules](instructions.md#where-instructions-go), e.g. `["latex"]` (not in the hint file) |

## `[tools]`

| Option | Default | What it does |
|---|---|---|
| `update_max_age_hours` | `12` | update the agent CLIs before a launch if they are older than this; `0` = every launch |

## Agent commands and identities

Each agent has a section with the command `agentbox <project> <agent>` starts, and the
identity agentbox tells the agent about:

```toml
[agents.claude]
cmd = ["claude", "--dangerously-skip-permissions"]
git = "Claude <noreply@anthropic.com>"
```

| Option | What it does |
|---|---|
| `cmd` | the start command, e.g. to add a model flag. The defaults turn permission prompts off; the sandbox is the boundary. |
| `git` | the agent's own identity. Commits still use your git name and email; this value is only *told* to the agent, so your instructions can ask for a `Co-authored-by` trailer or `--author`. |
| `skills` | where the agent looks for personal skills (don't change unless the CLI moved them) |

The defaults for all four agents are in
[`defaults.toml`](https://github.com/KrishnadevN/agentbox/blob/main/defaults.toml).
Codex, Antigravity and Copilot use `.invalid` placeholder addresses; replace them with
real vendor addresses if you want them.

## `[host]` (host file only)

`agentbox-prep.sh` creates `~/.config/agentbox/hosts/<hostname>.toml`:

| Option | What it does |
|---|---|
| `label` | the machine's name shown to agents, e.g. `laptop`, `workstation` |
| `gpu` | `none` (GPU support is on the roadmap) |
| `linger` | `true` only for machines you use over SSH: pods keep running after you log out (applied by `agentbox-prep.sh`) |
| `tex_root` | your TeX Live installation, e.g. `/usr/local/texlive/2026` (used by the `docs` profile) |

## Folder locations

agentbox itself runs from wherever you cloned it (`~/.agentbox` in these docs). The
folders it uses can be changed with environment variables. Set them in your shell's
startup file before your first project, so that every agentbox command, the shell
integration and its completion see the same values:

```
export AB_PROJECTS=~/code               # bash, zsh: in ~/.bashrc or ~/.zshrc
set -Ux AB_PROJECTS ~/code              # fish: once, kept for all sessions
```

| Variable | Default |
|---|---|
| `AB_PROJECTS` | `~/Projects` |
| `AB_AGENTS` | `~/.agents-projects` |
| `AB_CONTEXT` | `~/.agents-context` |
| `AB_CONFIG` | `~/.config/agentbox` (follows `XDG_CONFIG_HOME` if set) |
| `AB_STATE` | `~/.local/share/agentbox` |

!!! warning "Choose them before your first project"
    There is no command to move existing folders to a new location, and moving them by
    hand is not tested. For example, your repositories' `agent` remotes point to the
    agents' copies by their full path.

## Command-line options

These work with `up`, `restart`, the agent actions and `shell`, and apply to this run:

| Option | What it does |
|---|---|
| `--runtime runsc\|crun` | choose the runtime |
| `--mem 32G`, `--cpus N` | limit this project |
| `--ro PATH` | show a folder read-only (also `project:<name>`, `agents:<name>`); repeatable |
| `--offline` | no network |
| `--no-update` | don't update the agent CLIs first |
