# Daily workflow

Agents work in their own copy of your project and commit there. You bring their commits
into your own repository, look at them, keep what you like, and push. This page shows
the simplest way to do that. Everything else (signing, co-author lines, other merge
styles) is optional and shown in the boxes; use what fits the way you work.

## One round, step by step

Run these one step at a time, and read what each one says before you go on.

**1. Review.** Bring the agents' commits into your repository and look at them:

```
agentbox website fetch                   # agent commits appear as agent/* branches
cd ~/Projects/website
git switch main                          # your own branch
git log --oneline main..agent/main       # what did they do?
git diff main...agent/main               # read the changes
```

`fetch` copies the agents' commits into your repository as branches named
`agent/<branch>`. Fetching is safe: git does not run anything from the repository it
fetches from. Take your time with `log` and `diff`; this is the moment you decide what
enters your project.

**2. Merge.** Take the commits as they are:

```
git merge --ff-only agent/main
```

This moves your `main` forward to the agents' last commit. It only works if `main` has
no commits of its own since the agents started.

!!! warning "If git says it is not possible to fast-forward, stop here"
    Don't push or sync yet. Read [Your branch moved on too](#your-branch-moved-on-too)
    first.

**3. Publish.** Push from your machine, with your credentials, and give the agents your
latest commits through a read-only remote called `upstream`:

```
git push
agentbox website sync
```

After a sync, the agents update their copy with:

```
git fetch upstream && git rebase upstream/main
```

They are told this in their context file, so usually you only need to say "please sync
with upstream". You can also ask them to merge instead of rebase.

!!! warning "Review build files with extra care"
    Before you run anything from the agents' changes on your own machine, look closely
    at build files and scripts: `Makefile`, `package.json` scripts, `pyproject.toml`,
    CI files, `.envrc`. A change there runs on your machine the next time you build.

### Your branch moved on too

If you committed to `main` yourself while the agents worked, `--ff-only` refuses. Pick
one of these:

- **Cherry-pick** the agents' commits you reviewed onto your branch (all of them, or
  single ones by ID):
  ```
  git cherry-pick main..agent/main
  ```
- **Merge** them: `git merge agent/main`. This keeps both histories and adds a merge
  commit.

Then push and sync as above.

## Optional habits

These are not needed for agentbox to work. They are here because people often ask.

??? tip "If you want to sign your commits"
    Agents cannot sign (there are no keys in the sandbox, by design). You can sign their
    commits in your repository before you push. This works on a straight line of
    commits, so do it after `--ff-only` or cherry-picking, not across a merge:

    ```
    git rebase --force-rebase -S origin/main     # re-creates and signs every new commit
    git log --show-signature origin/main..       # check
    git push
    ```

    Signing re-creates the commits, so their IDs change. That is fine: after your next
    `sync`, the agents' `git rebase upstream/main` notices that the changes are already
    upstream and drops their old copies by itself.

    Don't use this rebase on a branch with merge commits: a rebase flattens merges and
    can lose conflict fixes made in them.

??? tip "If you want agents to add a co-author line (or follow other commit rules)"
    agentbox never rewrites commits. Agents commit with your git name and email, and
    their context file tells them their own identity (for example
    `Claude <noreply@anthropic.com>`; you can change it in the
    [configuration](configuration.md#agent-commands-and-identities)). To get a trailer,
    a commit style, or commits under the agent's own name, say so in your
    [instructions](instructions.md), for example in
    `~/.agents-context/instructions/all.md`:

    ```markdown
    ## Commits
    Write small commits with clear messages. Add a trailer
    `Co-authored-by: <your agentbox identity>` to each commit.
    ```

    Agent CLIs may add their own trailer by default (Claude Code does). Change that in
    the CLI's settings if you don't want it.

??? tip "If you want agents to work on branches"
    Ask them in your instructions to commit on a branch per task. Each branch shows up
    as `agent/<branch>` after `fetch`, and you review and merge each one as above:
    `git log --oneline main..agent/<branch>`.

## Keep out of the agents' copy

The agents work in `~/.agents-projects/<project>`. **Treat that folder as untrusted.**
An agent can write git settings there that run a program the next time *anyone* runs
git in that folder, including your shell prompt (which runs `git status` for you) or
your editor's git panel. So:

- Don't open `~/.agents-projects/*` in an editor with git support, and don't run git
  there. The shell integration turns git off in that folder for exactly this reason.
- Looking at files there (PDFs, images, a built site) is fine.
- Bring the agents' work into your own repository with `fetch` instead, as above.

## Where next

- [Agent instructions](instructions.md): commit rules, private notes, skills.
- [Inside the containers](containers.md): looking around in the sandbox yourself.
