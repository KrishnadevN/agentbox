# Logins

You log in once per agent and project, with your normal subscription account. Each
agent's config folder (login, settings, plugins, conversations) lives in its home for
that project, `~/.local/share/agentbox/home/<project>/<agent>/`. It is kept between
runs and never shared with another project, so an agent in one project cannot read
another project's conversations, and `/resume` lists only this project's.

Only two optional tokens are shared between projects: the Copilot token and the
long-lived Claude token, both described below.

## Claude Code

Start it (`agentbox <project> claude`), type `/login`, open the link on your machine
and paste the code.

### Log in once for all projects (optional)

Instead of `/login` in every project, you can use one long-lived token:

1. On any machine with Claude Code, run `claude setup-token` and copy the token.
2. Save it, readable only by you and without the token in your shell history. This
   works from bash, zsh and fish; paste the token at the prompt:
   ```
   bash -c 'umask 077; f=~/.local/share/agentbox/auth/claude.env
     read -rsp "Token: " t && echo && [ -n "$t" ] &&
     printf "CLAUDE_CODE_OAUTH_TOKEN=%s\n" "$t" > "$f" && chmod 600 "$f"'
   ```
   Or write the file by hand: one line `CLAUDE_CODE_OAUTH_TOKEN=<token>`, no quotes, no
   `export`, and `chmod 600` it.
3. Restart running projects: `agentbox <project> restart`.

Only the claude containers receive it, and it takes precedence over a `/login` in a
project. It uses your subscription, like `/login`.

!!! warning "What to know about the shared token"
    - It can only make model requests: claude.ai connectors and Remote Control are not
      available with it. `/login` in a session switches that session back.
    - It lasts up to a year. Revoke it in your claude.ai settings.
    - The claude container of every project that runs Claude can read it, so one leak
      exposes your subscription everywhere until you revoke it.
    - After adding, replacing or removing the file, restart running projects. Until
      then they keep the old token, even a removed one.

## Codex

1. Turn on device-code login in your ChatGPT security settings.
2. Open a shell in Codex's container: `agentbox <project> shell codex`.
3. Run `codex login --device-auth`, follow the steps, and `exit`.
4. Start Codex: `agentbox <project> codex`.

Codex has no long-lived token for personal plans, so you log in once per project.

## Antigravity

Start it (`agentbox <project> agy`), open the link and paste the code. Like Codex, it
needs one login per project.

## GitHub Copilot

!!! warning "Don't use `/login` for Copilot"
    That token can also act on your repositories, so an agent could push with it.

Instead, create a fine-grained token on your personal GitHub account with only the
**Copilot Requests** permission, and save it the same way as the Claude token:

```
bash -c 'umask 077; f=~/.local/share/agentbox/auth/copilot.env
  read -rsp "Token: " t && echo && [ -n "$t" ] &&
  printf "COPILOT_GITHUB_TOKEN=%s\n" "$t" > "$f" && chmod 600 "$f"'
```

Only the copilot container receives it. Restart running projects after changing it.

## Settings you want in every project

Settings you make in one project (a status line, preferred options) stay in that
project. To give every new project the same start, see
[shared agent defaults](instructions.md#shared-agent-defaults). Never put login files
there: copies of a login log each other out.

??? note "Details: why not share one login folder?"
    agentbox 0.1 did, and every project's conversations, history and memories ended up
    in one place: `/resume` mixed projects, and an agent in one project could read
    another project's transcripts. Copying login files instead does not work either:
    Claude Code and Codex rotate their refresh tokens, so copies log each other out.
