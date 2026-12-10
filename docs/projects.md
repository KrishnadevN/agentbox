# Projects

A project is simply a git repository in `~/Projects`. There is nothing to register:
agentbox finds your repositories every time you run it, so nothing goes out of sync.

## What counts as a project

- A folder with its own `.git` folder and at least one commit, anywhere up to four
  levels below `~/Projects`, for example `~/Projects/research/Survey/Survey-paper`.
- The project's **name** is the repository's folder name (`Survey-paper`). You use it
  in every command: `agentbox Survey-paper claude`.

A few things are skipped, so that every project has exactly one path:

- Hidden folders.
- Folders inside a repository (nested repositories and submodules are not projects).
- Symlinked folders: agentbox does not follow symlinks in `~/Projects`. (`~/Projects`
  itself may be a symlink.)
- Linked worktrees (`git worktree add`): they have a `.git` *file*, and share their main
  checkout's remotes and branches. Use the main checkout.

!!! note "Names must be unique"
    If two repositories share a folder name, agentbox lists both paths and refuses that
    name until you rename one. Names may use letters, digits, `_`, `.` and `-` (`.` and
    `-` not as the first character). A few words are reserved for agentbox commands (`list`,
    `down-all`, `rename`, `__projects`); such folders get an error that says so.

## Folders, groups and tags

The folders above a project are useful for more than order:

- `agentbox list` shows your projects as a tree (category → group → repository), with
  whether each has a config file, an agent copy and a running pod.
  `agentbox list research` shows one folder.
- Settings and instructions can apply to **every project below a folder**: see
  [group files](configuration.md#group-files) and
  [folder instructions](instructions.md#where-instructions-go).
- Tags: `tags = ["paper", "2026"]` in a project file, then `agentbox list --tag paper`.

## Moving and renaming

**Moving** a repository to another folder of `~/Projects` (say from `research/` to
`teaching/`) needs no command: agentbox keeps everything under the project's name and
finds the folder anew on every call. The settings and instructions of the new folders
apply from the next start; `agentbox <project> restart` applies them to a running pod.

**Renaming** (for example from a placeholder to `JournalName2027`):

1. `agentbox-down <old>`
2. Rename the repository folder (you can move it at the same time).
3. `agentbox rename <old> <new>`
4. `agentbox <new>`

`agentbox rename` moves the agents' copy, each agent's login and conversations, the
private project files and instructions, and `~/.config/agentbox/projects/<old>.toml`,
and points your repository's `agent` remote to the new copy.

!!! warning "Rename before the first start under the new name"
    A start creates a fresh, empty copy under the new name, and `rename` then refuses to
    overwrite it. Don't start either name until `rename` has finished.

??? note "Details: when `rename` refuses, and what it leaves alone"
    It changes nothing if a pod for either name exists (stop it with
    `agentbox-down <name>`), if any target already exists, if git cannot run, or if a
    name cannot be used. Each move is a single rename that never copies or overwrites.
    It does not update references to the old name in other files (`project:<old>`,
    `agents:<old>` in config files), and it leaves the old systemd slice file in
    `~/.config/systemd/user/`, which is harmless. Internally, it also moves the bridge
    repository and the generated context folder.

## Where next

- [Configuration](configuration.md): a file per project, per folder, per machine.
