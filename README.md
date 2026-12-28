English | [中文](README.cn.md) | [X-CMD](https://x-cmd.com/) | [Package Catalog](https://x-cmd.com/pkg/) | [Source Data](https://github.com/x-cmd-pkg/x-cmd-pkg)

<p align="center">
  <a target="_blank" href="https://x-cmd.com/">
    <img src="https://cdn.jsdelivr.net/gh/Zhengqbbb/Zhengqbbb@v1.2.6/x-cmd/x-cmd-lottiefiles.svg" alt="x-cmd-logo" width="360">
  </a>
</p>

<h1 align="center">X-CMD PKG</h1>

<p align="center">
  <b>Put 600 curated command-line tools on your machine — no root, no compiling, use them right away, remove them cleanly</b>
  <br>
  <a href="https://x-cmd.com/pkg/">https://x-cmd.com/pkg</a>
</p>

<p align="center">
  <a href="https://github.com/x-cmd/pkg/stargazers">
    <img alt="stars" src="https://img.shields.io/github/stars/x-cmd/pkg?style=flat-square&label=stars&color=0969DA">
  </a>
  <img alt="pkg version" src="https://img.shields.io/github/v/release/x-cmd/pkg?label=pkg&labelColor=0969DA&color=0969DA">
  <a href="https://github.com/x-cmd/pkg/actions/workflows/test-smoke.yml">
    <img alt="smoke-test" src="https://github.com/x-cmd/pkg/actions/workflows/test-smoke.yml/badge.svg">
  </a>
  <a href="https://github.com/x-cmd/pkg/actions/workflows/test-xbin.yml">
    <img alt="xbin-test" src="https://github.com/x-cmd/pkg/actions/workflows/test-xbin.yml/badge.svg">
  </a>
  <img alt="license" src="https://img.shields.io/github/license/x-cmd/pkg?label=license&labelColor=107fbc&color=107fbc">
  <img alt="platforms" src="https://img.shields.io/badge/platform-linux%20%7C%20macOS%20%7C%20Windows-107fbc?labelColor=107fbc">
</p>

<p align="center">
  <b>Try it with nothing to configure:</b>
  <code>eval "$(curl https://get.x-cmd.com)"</code>
  →
  <code>x pkg update</code>
  →
  <code>x env use jq</code>
</p>

---

## Table of Contents

- [60 seconds to running](#60-seconds-to-running)
- [What you can install](#what-you-can-install)
- [How this differs from the usual way](#how-this-differs-from-the-usual-way)
- [Wednesday smoke tests](#wednesday-smoke-tests)
- [What is inside the bundle](#what-is-inside-the-bundle)
- [Release history](#release-history)
- [Ecosystem](#ecosystem)
- [License](#license)

---

## 60 seconds to running

You do **not** need to clone this repository to use it. Install X-CMD and let `x pkg` do the work:

```sh
# 1. Install X-CMD
eval "$(curl https://get.x-cmd.com)"

# 2. Refresh the package catalog (~533 KB, sha512 verified)
x pkg update

# 3. Browse what's available
x pkg ll

# 4. Install a package and use it right away
x env use jq
```

The download source switches with your network: Aliyun OSS inside mainland China, GitHub
elsewhere — no configuration needed.

Once installed, the tool is reachable directly and on `PATH`, and the installed set stays easy to
list and remove:

```sh
x jq --version        # run it directly through X-CMD
jq --version         # after `x env use jq`, it is on PATH
x env ls             # list every installed package
x env unuse jq       # uninstall and reclaim the space
```

## What you can install

`v0.1.3` carries metadata for **598 packages across 57 categories** — from everyday commands like
`rg`, `fd` and `jq` to modern tooling like `claude-code`, `codex`, `lazygit` and `k9s`. Each one
installs with a single command, and it downloads **only the tool you asked for**.

Every old command in your terminal has a modern replacement:

| Already on your system | Install with x-cmd | Why |
| --- | --- | --- |
| `grep` | `rg` | faster, colored |
| `find` | `fd` | simpler syntax |
| `cat` | `bat` | syntax highlighting |
| `ls` | `eza` | icons + git status |
| `ps` | `procs` | colored, sortable |
| `curl` | `httpie` | readable syntax |
| `top` | `btop` | graphical monitor |
| `git` | `lazygit` | a TUI for git |

The [package catalog](https://x-cmd.com/pkg/) lists all of them, with versions, sources and
checksums.

## How this differs from the usual way

| | `apt install` | `x env use` |
| --- | --- | --- |
| **Permissions** | needs root | none needed |
| **Location** | system directories | `~/.x-cmd` |
| **Dependencies** | pulls in the whole tree | downloads only this one |
| **Removal** | needs sudo | `x env unuse` to drop |

The bundle itself is a plain `tar.gz` under [`dist/`](dist) and is **metadata only** — the actual
binaries are still downloaded from each project's own release channel, and this bundle tells
`x pkg` exactly where to find them, which version suits your OS/architecture, and what its
checksum must be.

## Wednesday smoke tests

Before a bundle ships, every package is installed and **actually run** across Linux / macOS /
Windows in both the `cn` and `internet` regions:

- **3801 checks** — 3137 passed, 495 failed, 169 skipped — an overall pass rate of **86.4%**
  (skipped checks are excluded from the denominator)
- **7 platform × region combinations** — `linux.x64.cn` highest at 92.5%, `darwin.arm64.cn` lowest
  at 80.8%
- **Per-package results are committed to [`doc/`](doc)** — the state of any package on any platform
  is inspectable without a CI login

## What is inside the bundle?

<details>
<summary><b>The eight top-level directories of vX.Y.Z.tar.gz</b></summary>

| Path | Contents |
| --- | --- |
| `pkg/` | **Package metadata** — the core of the bundle. One directory per package, grouped into categories. |
| `install/` | **System package index** — apt/dnf/apk/npm/pip/cargo/go package lists for `x install`. |
| `npm/` | npm package name → tarball index (`data.list`). |
| `pip/` | PyPI package index (`data.list`). |
| `luarocks/` | LuaRocks manifest list. |
| `llmf/` | Local LLM model catalog (14 models). |
| `cosmo/` | Cosmo / llamafile model catalog. |
| `se/` | `se` search-engine shortcut data. |

</details>

## Release history

<details>
<summary><b>Full version list</b></summary>

| Version | Packages | Bundle size | First release | Latest build |
| --- | ---: | ---: | --- | --- |
| [v0.1.3](https://github.com/x-cmd/pkg/releases/tag/v0.1.3) | 598 | 533 KB | 2026-04-29 | 2026-12-19 |
| v0.1.2 | 597 | 882 KB | 2025-02-20 | 2026-04-28 |
| v0.1.1 | 573 | 753 KB | 2024-06-07 | 2025-02-20 |
| v0.1.0 | 538 | 682 KB | 2024-04-18 | 2024-06-07 |
| v0.0.9 | 536 | 656 KB | 2024-04-03 | 2024-04-20 |
| v0.0.8 | 532 | 572 KB | 2024-03-22 | 2024-04-18 |
| v0.0.7 | 529 | 558 KB | 2024-03-01 | 2024-03-22 |
| v0.0.6 | 500 | 539 KB | 2024-01-27 | 2024-03-01 |
| v0.0.5 | 367 | 289 KB | 2023-12-22 | 2024-01-31 |
| v0.0.4 | 285 | 180 KB | 2023-11-20 | 2023-12-22 |
| v0.0.3 | 197 | 197 KB | 2023-11-14 | 2023-11-20 |
| v0.0.2 | 189 | 190 KB | 2023-10-13 | 2023-11-09 |
| v0.0.1 | 171 | 256 KB | 2023-06-20 | 2023-10-13 |

</details>

Earlier versions are listed on [Releases](https://github.com/x-cmd/pkg/releases).

> Shipping continuously since June 2023. A version stays *current* while it is the one X-CMD
> resolves by default, and is rebuilt as packages are added or upgraded. The archive in `dist/` is
> always the **latest build** of that version, so the package count and size above reflect the
> newest build, not the first one.

## Ecosystem

| Project | Description |
| --- | --- |
| [x-cmd/x-cmd](https://github.com/x-cmd/x-cmd) | The X-CMD shell toolkit itself — 300+ POSIX shell modules. |
| [x-cmd-pkg/x-cmd-pkg](https://github.com/x-cmd-pkg/x-cmd-pkg) | Package definitions — where new packages are actually authored. |
| [x-cmd-pkg/release](https://github.com/x-cmd-pkg/release) | Build output mirror (GitHub + Codeberg). |
| [x-cmd/get](https://github.com/x-cmd/get) | The official installation script. |
| [x-cmd.com](https://x-cmd.com/) | Official site and package catalog. |

> **This repository distributes the resource bundle.** Package definitions are authored and
> maintained in [`x-cmd-pkg/x-cmd-pkg`](https://github.com/x-cmd-pkg/x-cmd-pkg); this repo only
> stores the built artifacts, the release history, and the CI test reports.

## License

Copyright 2021 Li Junhao (l@x-cmd.com)

Licensed under the [Apache License, Version 2.0](LICENSE).
