# Image layers

Each project runs on one image, called its **profile**. The images are built on your
machine from small layers, and you can add your own packages and layers without
touching agentbox itself.

## The included profiles

They build on each other, so `docs` has everything `python` and `base` have:

| Profile | Builds on | Adds |
|---|---|---|
| `base` | Ubuntu 24.04 | shell tools, git, Node LTS, and the file tools agents reach for: poppler (`pdftotext`, `pdfinfo`), qpdf, Ghostscript, ImageMagick (with `magick`), exiftool, pandoc, sqlite3, 7-zip, ripgrep, fd, jq, shellcheck |
| `python` | `base` | compilers, OpenBLAS, uv |
| `web` | `python` | pnpm and the system libraries for headless Chromium (Playwright) |
| `docs` | `python` | Typst, fonts, and TeX Live mounted from the host |

Choose one in the project file, for example `profile = "web"`. The default is `python`.

## How a layer is made

A layer is a folder with up to four optional parts, applied in this order:

| Part | What it does |
|---|---|
| `packages.txt` | Ubuntu (apt) packages, one or more per line, `#` comments allowed |
| `files/` | copied into the image root (`files/etc/foo` → `/etc/foo`) |
| `setup.sh` | a bash script run as root |
| `env.txt` | `KEY=VALUE` lines, set in the image's environment |

The package's layers are in
[`images/`](https://github.com/KrishnadevN/agentbox/tree/main/images), and
`images/profiles.toml` says which layer builds on which. Each layer becomes the image
`localhost/sbx-<name>:latest`.

## Your own layers

Your additions live in `~/.config/agentbox/images/`, with the same layout:

- **Add to an existing layer:** a folder with the same name adds its parts to the
  package's layer. For example, `~/.config/agentbox/images/base/packages.txt` adds
  packages to every image.
- **Add a new layer:** a new folder plus an entry in
  `~/.config/agentbox/images/profiles.toml`:
  ```toml
  [julia]
  parent = "python"
  ```
  Build it with `agentbox-build julia` and use it with `profile = "julia"`.
- **Combine layers:** a layer can also take the parts of other layers without building
  on them, with `include`. For a project that needs both web and docs tools:
  ```toml
  [webdocs]
  parent = "web"
  include = ["docs"]
  ```
  See [`examples/images/profiles.toml`](https://github.com/KrishnadevN/agentbox/blob/main/examples/images/profiles.toml).

??? note "Details: how `include` works"
    The included layers' own parts (not their parents) are applied first, in order, then
    the layer's own. A layer's parts are never applied twice in one image: including
    something the parent image already has is an error, and so is a cycle. Included
    parts are stored again in this image, so it is larger than one built on top. Layers
    that use `docs`, as parent or include, get TeX Live mounted.

## Rebuilding

After changing a layer, rebuild it, the layers on top of it and the layers that include
it. `agentbox-build` alone rebuilds everything; `agentbox-build <layer>...` only the
ones you name. Then restart the projects that use it: `agentbox <project> restart`.

!!! tip "Just one package for one project?"
    You may not need an image at all: agents can install Python and Node packages into
    the project or their home folder. See
    [Adding tools](containers.md#adding-tools).

??? note "Details: reproducible builds"
    Images are built with plain containers (`crun`), because the inputs are yours and
    builds under gVisor are slow. For reproducible builds, pin the base image digest in
    `images/profiles.toml` (`from = "docker.io/library/ubuntu:24.04@sha256:<digest>"`).
    Node is installed from nodejs.org at build time; rebuild to update it.
