# FAQ

Short answers, with links to the details.

### Can agents push to GitHub?

No. agentbox passes none of your git credentials into the sandbox, and outgoing SSH is
blocked. Agents commit; you [fetch, review and push](daily-workflow.md). The exception is
a credential you give them yourself, for example a Copilot `/login` token, which is why
[Copilot uses a limited token](logins.md#github-copilot).

### Can agents see my other projects, or my home folder?

No. Each project's pod sees only its own copy, its own logins and conversations, and
shared package caches, plus folders you add yourself. See
[How it works](how-it-works.md#what-the-sandbox-allows).

### Can agents use the internet?

Yes, the public internet is open, so web search, package installs and documentation
work. Your LAN, tailnet and host services are blocked. For a project without
any network, use `--offline` for one run, or set this in the project file and restart
a running pod (`agentbox <project> restart`):

```toml
[network]
mode = "offline"
```

Keep in mind that an agent can send anything it can read to a website; see
[what agentbox does not protect](how-it-works.md#what-agentbox-does-not-protect).

### Why do I log in once per project?

So that one project's conversations and history stay invisible to another, and
`/resume` lists only this project's sessions. For Claude Code you can
[log in once for all projects](logins.md#log-in-once-for-all-projects-optional) with a
long-lived token.

### Can I open the agents' copy in my editor?

Look at files there, yes (PDFs, images, a built site). But don't run git or open it in
an editor with git support: an agent could have planted git settings that run a
program. [Why, and what to do instead](daily-workflow.md#keep-out-of-the-agents-copy).

### Is gVisor slow? Can I use normal containers?

Most work feels the same. Heavy file activity, some dev servers and browsers are slower
or don't work. Switch one run with `--runtime crun`, a project with
`[runtime] default = "crun"`, or only the dev container with `dev_runtime = "crun"`.
With `crun`, the project shares your kernel. See [Configuration](configuration.md#runtime).

### How do I get a shell inside the sandbox?

`agentbox <project>` opens bash in the `dev` container; `agentbox <project> shell claude`
opens one in Claude's container. See [Inside the containers](containers.md).

### How do I install more programs?

Agents can install Python and Node packages into the project themselves. For system
packages, add them to an image layer and rebuild. See
[Adding tools](containers.md#adding-tools).

### Do I have to sign commits, or add co-author lines?

No, both are optional. If you want to, the [daily workflow](daily-workflow.md#optional-habits)
shows how.

### Do agents keep running when I close the terminal?

Only if you started them inside tmux (or similar) on the host. Pods also stop when you
log out, unless `linger = true` is set in the [host file](configuration.md#host-host-file-only).

### Does it work on macOS or Windows?

No, agentbox is Linux only. [Docker Sandboxes](alternatives.md) runs on macOS and
Windows.

### Can agents run containers (Docker, Podman) inside the sandbox?

Not today. Nested containers are an experiment on the [roadmap](ROADMAP.md).

### Can I use API keys or cloud providers instead of a subscription?

Not yet; it is planned (see the [roadmap](ROADMAP.md)). Today agentbox supports
subscription logins and the Claude and Copilot tokens described on [Logins](logins.md).
