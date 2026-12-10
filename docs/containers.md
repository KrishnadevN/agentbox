# Inside the containers

Sometimes you want to look around in the sandbox yourself: check why a build fails, try
a command an agent ran, or see whether a website is reachable. This page shows how to
get a shell in each container, what you find there, and how to add tools.

## Which containers a project has

Every project runs as one pod named `ab-<project>`, with one container per agent and
one for you:

| Container | Has a login? | Good for |
|---|---|---|
| `claude`, `codex`, `agy`, `copilot` | yes, only its own agent's | running that agent; fixing its login or settings |
| `dev` | no | your own shell, dev servers, builds, trying things out |

Only the agents listed in the project's `agents` setting get a container, and `dev`
exists unless you set `dev = false` (see [Configuration](configuration.md)). All
containers of a project share `/work` and the network, so a server started in `dev`
is reachable from the agents at `localhost`.

## Opening a shell

```
agentbox website                 # a shell in the dev container
agentbox website shell           # the same
agentbox website shell claude    # a shell in Claude's container
```

These commands start the pod first if it isn't running. The shell is **bash**, it
starts in `/work`, and you leave it with `exit` or ++ctrl+d++. The pod keeps running
after you leave; `agentbox website down` stops it.

To run a single command in a running pod, without starting anything, use the low-level
command:

```
agentbox-enter website dev python3 --version
agentbox-enter website codex codex login --device-auth
```

!!! warning "A shell in an agent's container can see that agent's login"
    For everyday work use `dev`, which has no logins. Use an agent's container when you
    need to, for example to log in to Codex or to look at an agent's settings.

??? note "Details: `agentbox-enter` skips two things"
    It does not start the pod and does not tell you when changed settings need a
    restart. `agentbox <project> shell` does both.

## What you find there

You are `root` in the container, which is your own user on the host, without any
special privileges. The image itself is read-only; these places are where things live:

| Path | What it is | Kept after a restart? |
|---|---|---|
| `/work` | the agents' copy of the project, shared by all containers | yes |
| `/home/agent` | this container's home: the agent's login, settings and conversations for this project (`~/.local/share/agentbox/home/<project>/<container>` on your machine) | yes |
| `~/.cache/uv`, `~/.npm`, `~/.local/share/pnpm` | package caches, shared by all projects | yes |
| `/upstream` | your commits, read-only (`git fetch upstream`) | updated by `sync` |
| `/data/<name>`, `/ref/<name>` | folders you listed in `data_ro` / `ref_ro`, read-only | yes |
| `/work/.agentbox` | private project files (see [Agent instructions](instructions.md#private-project-files)) | yes |
| `/opt/agentbox/tools` | the agent CLIs (`claude`, `codex`, `agy`, `copilot`), read-only, on the `PATH` in every container | updated by `agentbox-update-tools` |
| `/etc/agentbox/context.md` | the context file agentbox wrote for this container | rewritten on start |
| `/tmp`, `/run`, `/var/tmp` | scratch space in memory | no |
| everything else | the image: read-only | rebuilt by `agentbox-build` |

Useful environment variables: `AGENTBOX_PROJECT`, `AGENTBOX_AGENT`,
`AGENTBOX_RUNTIME` (`runsc` or `crun`), `AGENTBOX_CPUS`, `AGENTBOX_MEM`, and the
thread variables (`OMP_NUM_THREADS`, `OPENBLAS_NUM_THREADS`, `MAKEFLAGS`, ...), which
follow the project's CPU limit.

Which programs are installed depends on the project's image (`profile`): shell tools,
git, Node, Python, PDF and image tools in every image, compilers and `uv` from
`python` on, and so on. The full list is on [Image layers](images.md).

## Adding tools

Because the image is read-only, `apt install` does not work inside a container. There
are three ways to add something, from quick to permanent:

1. **For one project, by the agents or you:** install into the project or the home
   folder. A virtual environment (`uv venv`, `uv add ...`), `npm install` in the
   project, or `uv tool install ...` / `pip install --user ...` into `/home/agent`.
   These stay after a restart. The home folder belongs to one container, so a tool
   installed in `dev`'s home is not in `claude`'s. `~/.local/bin` is not on the
   `PATH`; call such tools by their full path or through `uv run`.
2. **For every project: add packages to an image.** Put Ubuntu package names, one or
   more per line, into a file in your own config folder:
   ```
   ~/.config/agentbox/images/base/packages.txt        # adds to every image
   ~/.config/agentbox/images/python/packages.txt      # only python and the layers on top
   ```
   Then rebuild and restart:
   ```
   agentbox-build
   agentbox website restart
   ```
3. **For a group of projects: make your own layer**, with packages, files, a setup
   script and environment variables. See [Image layers](images.md#your-own-layers).

!!! tip "Another shell, like zsh or fish"
    Add `zsh` (or `fish`) to `~/.config/agentbox/images/base/packages.txt`, rebuild, and
    open it with `agentbox-enter website dev zsh`. `agentbox website shell` always
    opens bash.

## Troubleshooting from inside

- **Is the network the problem?** `curl -I https://example.org` should work; your LAN,
  tailnet and host services are blocked on purpose. On your machine,
  `agentbox website blocked` lists what the rules refused.
- **Does a tool fail strangely under gVisor?** Try the same command with plain
  containers: `agentbox website restart --runtime crun`, then `agentbox website shell`.
  If it works there, it is a gVisor limitation; you can set `runtime` per project (see
  [Configuration](configuration.md)).
- **Are the containers running?** `agentbox website status` on your machine.

More symptoms and fixes: [Troubleshooting](troubleshooting.md).
