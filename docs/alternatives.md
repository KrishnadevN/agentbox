# Alternatives

agentbox is one way to do this. Depending on what you need, another tool may serve you
better:

- **[Docker Sandboxes](https://docs.docker.com/ai/sandboxes/)** puts each agent session
  in its own microVM with its own kernel and Docker daemon. A proxy on the host enforces
  network rules and adds credentials to requests, so even subscription logins never enter
  the sandbox. It runs on macOS, Windows and Linux (officially Ubuntu), needs a Docker
  account and KVM, and lets agents build and run containers. If you are on one of those
  platforms and want the strongest boundary with the least setup, start there. Check its
  defaults: SSH agent forwarding is on, which lets the agent use your SSH keys.
- **[NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell)** focuses on policy: network
  access is denied by default and granted per destination and program, and credentials are
  replaced by placeholders. Its credential model is built around API keys.
- **The agents' own sandboxes** (Claude Code, Codex and Antigravity all have one) limit
  what individual commands can do. They are useful when you approve actions yourself;
  their makers recommend an outer sandbox for fully autonomous use.

## Where agentbox fits

Linux only, rootless, no account and no KVM requirement, works on Arch and Fedora
Atomic, open internet by default with your local network blocked, your own image layers
and per-project settings, and a code base small enough to read.
