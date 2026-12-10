# Developing agentbox

Contributions are welcome. Start with
[`AGENTS.md`](https://github.com/KrishnadevN/agentbox/blob/main/AGENTS.md): it holds the
security rules and hard-won facts for anyone changing agentbox, human or agent. Planned
work is on the [roadmap](ROADMAP.md).

## Contributing

Bug reports are very welcome, especially from distributions and setups I can't test.
Please open an [issue](https://github.com/KrishnadevN/agentbox/issues) and include the
output of `scripts/agentbox-check.sh`, your distribution, kernel, Podman and gVisor
versions.

Pull requests are welcome too, with one request: keep agentbox small. It is meant to stay
a set of readable scripts around Podman and gVisor for terminal agents, not a platform.
Support for more distributions, fixes, and checks are the most useful contributions. Big
features (GUIs, cloud runs, a daemon) are probably better served by the tools under
[Alternatives](alternatives.md), and I may decline them for that reason. Before you
start something large, open an issue so we can talk about it first.

For pull requests: run `scripts/agentbox-check.sh` (both runtimes if you touched the
sandbox) and `shellcheck`, keep changes focused, and say if an agent wrote part of it.
That's fine here, as long as you have reviewed it.

!!! warning "Security problems"
    A way out of the sandbox, around the network rules, or to host files or credentials
    should not go into a public issue. See
    [`SECURITY.md`](https://github.com/KrishnadevN/agentbox/blob/main/SECURITY.md).

## Repository layout

```
bin/        commands: agentbox, agentbox-up/-down/-enter/-build/-update-tools/-new-worktree
lib/        shell helpers, config merging (cfg.py), project discovery (projects.py),
            image layers (images.py), rename (rename.py)
images/     profiles.toml and one folder per layer
scripts/    host preparation, check suite, TeX Live installer
examples/   config, host, group, project, instruction and agent-default examples
tests/      unit tests (python3 -m unittest discover -s tests)
docs/       this documentation and the roadmap
shell/      bash, zsh and fish integration
net/        egress rules        templates/   agent context file
config/     Podman entry for gVisor
```

## The documentation

The site is built with [Zensical](https://zensical.org) from the Markdown files in
`docs/`; navigation and theme are in `zensical.toml`. To preview it while you write
(needs only [uv](https://docs.astral.sh/uv/)):

```
uv run --no-project --with-requirements requirements-docs.txt zensical serve
```

Before you commit, build it the way CI does. This fails on broken links and anchors:

```
uv run --no-project --with-requirements requirements-docs.txt zensical build --strict
```

Link to files outside `docs/` by their GitHub URL; relative links must stay inside
`docs/`.

## License

agentbox is free software: you can redistribute it and/or modify it under the terms of
the GNU General Public License as published by the Free Software Foundation, either
version 3 of the License, or (at your option) any later version. See
[LICENSE](https://github.com/KrishnadevN/agentbox/blob/main/LICENSE).

It drives other programs (Podman, gVisor, nftables, systemd, the agent CLIs) but does not
include or redistribute them; each keeps its own license.
