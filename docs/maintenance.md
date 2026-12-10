# Maintenance

agentbox needs little care. This page lists what to update, and when.

## Agent CLIs

The agent CLIs (and npm) update themselves before a launch when they are older than 12
hours (`update_max_age_hours`). `agentbox-update-tools` updates them right now. They are
installed with each vendor's official installer, in a separate container without your
projects or logins.

## Images, gVisor and TeX Live

| What | How |
|---|---|
| Images (new Ubuntu packages, Node) | `agentbox-build`, then restart running projects |
| gVisor | `~/.agentbox/scripts/agentbox-prep.sh --update-runsc` |
| TeX Live | `~/.agentbox/scripts/agentbox-install-texlive.sh --update` |

After a system update that touches the kernel, Podman, passt, systemd or gVisor, run
the check suite again (both runtimes):

```
~/.agentbox/scripts/agentbox-check.sh
~/.agentbox/scripts/agentbox-check.sh --runtime crun
```

## Updating agentbox

`agentbox --version` prints the installed version.

1. Read the upgrade steps for the new version in the
   [changelog](https://github.com/KrishnadevN/agentbox/blob/main/CHANGELOG.md) first.
   Some versions ask you to stop all pods before updating.
2. Update the checkout:
   ```
   git -C ~/.agentbox fetch --tags && git -C ~/.agentbox checkout v<version>
   ```
   Or `git -C ~/.agentbox pull` if you follow `main`.
3. Follow the remaining steps from the changelog (often `agentbox-build`).

!!! note "Updating from a tarball instead of git?"
    Plain `tar x` over the old folder never deletes files that were removed in the new
    version. Unpack into a fresh folder instead.

## What agentbox stores where

| Where | What |
|---|---|
| `~/.agentbox` | agentbox itself |
| `~/.config/agentbox` | your configuration (trusted, never mounted) |
| `~/.agents-context` | your instructions, skills, agent defaults and private project files |
| `~/.agents-projects/<project>` | the agents' copies |
| `~/.local/share/agentbox/home/<project>/<agent>` | each agent's home: login, settings, conversations |
| `~/.local/share/agentbox/auth` | the optional Claude and Copilot tokens |
| `~/.local/share/agentbox/tools` | the agent CLIs |
| `~/.local/share/agentbox/cache` | shared package caches (uv, npm, pnpm) |
| `~/.config/systemd/user/agents*.slice` | resource caps |

There is no command yet to remove one project's data; `agentbox doctor` and
`agentbox clean` are on the [roadmap](ROADMAP.md).
