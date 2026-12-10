# Agent instructions

Agents do better work when they know how you like things done. agentbox already tells
each agent the basics of its sandbox; this page shows where to put your own rules,
notes, settings and skills, and which agents see what.

## What agents are told automatically

agentbox writes a small context file for every agent: which machine it is on, its
limits, how git and the network work in the sandbox, and both your git identity and its
own. You don't need to explain the sandbox yourself. In a container, it is at
`/etc/agentbox/context.md`, and each agent reads it as its personal instruction file
(`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.gemini/GEMINI.md`,
`~/.copilot/copilot-instructions.md`).

## Where instructions go

Your instructions come on top of that. Choose the place by who should see them:

| Where | Who sees it | Good for |
|---|---|---|
| `AGENTS.md`, `CLAUDE.md`, `.claude/`, `.agents/` in the repository | everyone who clones it | project rules you are happy to publish |
| `~/.agents-context/projects/<project>/` | only your agents, writable | private notes and rules for one project |
| `~/.agents-context/instructions/all.md` and `<agent>.md` | only your agents, read-only | your personal rules for every project |
| `~/.agents-context/instructions/<module>.md`, listed in `[context] instructions` | only your agents, read-only | rules for some projects (LaTeX, a language, a workflow) |
| `~/.agents-context/groups/<folder>/.../group.md` | only your agents, read-only | rules for every project below a folder of `~/Projects` |
| `~/.agents-context/project-instructions/<project>.md` | only your agents, read-only | private rules for one project that agents must not change |

The read-only files are added to each agent's context file in this order:

1. `all.md`, then `<agent>.md` (`claude.md`, `codex.md`, ...)
2. the modules, in the order you list them
3. the folder files, from the outermost folder inward
4. the project file

For `~/Projects/research/Survey/Survey-paper`, the folder files are
`groups/research/group.md`, then `groups/research/Survey/group.md`.

**Modules** are listed by file name without `.md`, for example
`[context] instructions = ["latex"]` in a group or project file. `all`, `dev` and agent
names are not module names (those files are added anyway). A missing module is skipped
with a warning. There is an example in
[`examples/instructions/latex.md`](https://github.com/KrishnadevN/agentbox/blob/main/examples/instructions/latex.md).

!!! tip "Restart after editing"
    After adding, removing or editing any of these files, the next
    `agentbox <project> <agent>` tells you to restart the project
    (`agentbox <project> restart`).

## Private project files

Everything in `~/.agents-context/projects/<project>/` appears in the sandbox at
`/work/.agentbox/`, and each entry is linked into `/work`. So a private `AGENTS.md` or
`.claude/` folder there works as if it were part of the repository. The links are
excluded from git, so they don't end up in commits.

Agents can write there too (notes, plans, memory files), which makes it a good place
for things that must not be published.

??? note "Details: when a name is already taken"
    If the repository already has a file with the same name, agentbox leaves the
    repository's file alone and tells you; the agent can still read the private one in
    `/work/.agentbox/`. Turn the whole feature off with `[context] project_files = false`.

## Shared agent defaults

Settings you make in one project (a status line, preferred options) stay in that
project's config folder. To give every project the same start, put files in
`~/.agents-context/agents/<agent>/` (`claude`, `codex`, `agy`, `copilot`), laid out like
the agent's config folder (`~/.claude`, `~/.codex`, `~/.gemini`, `~/.copilot`).

- On every launch, files that a project does not have yet are copied into it.
- Files that exist are never replaced, so changes made in a project stay. Delete the
  project's copy to get the default again.
- Each folder is visible, read-only, only to its own agent.

Example:
[`examples/agents/claude/`](https://github.com/KrishnadevN/agentbox/tree/main/examples/agents/claude)
(a status line).

!!! warning "Never put login files there"
    `.credentials.json`, `auth.json`, Copilot's `config.json`, Antigravity's account
    files: copies of a login log each other out.

??? note "Details: Codex, restarts and image versions"
    For Codex, `codex/config.toml` is not copied but read as Codex's system config,
    below each project's own `config.toml`, so edits reach every project. Creating or
    removing an agent's folder needs a restart of running projects; adding files to an
    existing folder does not. This needs images built with agentbox 0.2 or later
    (`agentbox-build`).

## Skills

Put skills in `~/.agents-context/skills/<name>/SKILL.md`. Every agent sees them in its
own personal skills folder (`~/.claude/skills`, `~/.agents/skills`, ...), read-only by
default.

??? note "Details: writable skills"
    `[context] skills = "rw"` makes them writable, but then an agent in one project can
    change a skill that agents in every other project use. `"off"` hides them.

## Commit conventions

agentbox never rewrites commits. If you want agents to add a `Co-authored-by` trailer,
commit in a certain style, or use their own identity, say so in your instructions. See
[the optional habits](daily-workflow.md#optional-habits) for an example.

## Keeping `~/.agents-context` in sync

`~/.agents-context` is just a folder. Make it a private git repository if you want to
sync it between machines. Never make it public: it holds your private notes.
