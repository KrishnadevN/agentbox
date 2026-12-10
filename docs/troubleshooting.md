# Troubleshooting

Find what you see in the tables below. If nothing fits, run
`~/.agentbox/scripts/agentbox-check.sh` and look for FAIL or WARN, and have a look
around [inside the containers](containers.md#troubleshooting-from-inside).

## Starting and running

| What you see | What to do |
|---|---|
| "agent CLIs missing" | run `agentbox-update-tools` |
| "build images first" | run `agentbox-build` |
| "config changed since start" | run `agentbox <project> restart` to apply your changes |
| "… missing: using the DEFAULT profile" | create `~/.config/agentbox/projects/<project>.toml` (it may be empty) |
| "pod … was started by an older agentbox" | run `agentbox <project> restart` |
| A project is not found | check the [rules for projects](projects.md#what-counts-as-a-project): symlinked folders, linked worktrees, hidden folders and folders deeper than four levels are skipped |
| "… is not enabled for …" | add the agent to `agents` in the project file |
| A gVisor container fails with a cgroup error | agentbox retries without `--cgroups=no-conmon`; then check section 8 of the check suite |
| "processes outside agents.slice" | the caps don't apply to those processes; use `--runtime crun` and open an issue |
| New files in `/work` belong to a number instead of you | don't add `--user` or `--userns`: agents must run as container root, which is you |

## Network and logins

| What you see | What to do |
|---|---|
| Name lookups hang in the sandbox, logins fail with "error sending request" | DNS: keep the default `dns = ["169.254.1.1"]` (Podman's forwarder to your host's resolver); public resolvers are often blocked on institutional networks |
| A website fails in the check | if it also fails from your machine, it's your network, not the sandbox |
| A LAN, tailnet or host test says reachable | stop using agentbox on that machine and open an issue with the output |
| Something an agent needs is blocked | `agentbox <project> blocked` shows which rule refused it. LAN, tailnet, host and SSH stay blocked by design. |
| A token change has no effect | restart the project: running pods keep the old token, even a removed one |

## Tools and dev servers

| What you see | What to do |
|---|---|
| The dev server doesn't reload | set `dev_runtime = "crun"` in the project file: separate gVisor sandboxes don't share file events |
| Chromium or Playwright fails | run it in the dev container with `dev_runtime = "crun"` |
| A tool fails strangely, works on the host | try `--runtime crun`; if it works there, it's a gVisor limitation |
| `apt install` fails in a container | the image is read-only by design: [add packages to an image](containers.md#adding-tools) |
| "OOM killer killed some processes" while running the check suite | expected: one check fills a sandbox's memory on purpose |

## Known problems of the agent CLIs

These happen without agentbox too:

- **Claude Code uses a lot of CPU or freezes after the laptop wakes up.** A known
  upstream bug with sessions left open over sleep. Restart the session, and close
  sessions before you suspend.
- **Codex says it "couldn't save diagnostic logs to its local database"** after a
  resume. A one-off write or lock failure on `~/.codex/logs_2.sqlite`; it does no harm.
  `codex doctor` should report everything as fine.

## Still stuck?

Please open an [issue](https://github.com/KrishnadevN/agentbox/issues) with the output of
`scripts/agentbox-check.sh`, your distribution, kernel, Podman and gVisor versions.
Security problems go through private reporting instead, see
[`SECURITY.md`](https://github.com/KrishnadevN/agentbox/blob/main/SECURITY.md).
