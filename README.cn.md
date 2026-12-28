[English](README.md) | 中文 | [X-CMD](https://x-cmd.com/) | [软件包目录](https://x-cmd.com/pkg/) | [源码数据](https://github.com/x-cmd-pkg/x-cmd-pkg)

<p align="center">
  <a target="_blank" href="https://x-cmd.com/">
    <img src="https://cdn.jsdelivr.net/gh/Zhengqbbb/Zhengqbbb@v1.2.6/x-cmd/x-cmd-lottiefiles.svg" alt="x-cmd-logo" width="360">
  </a>
</p>

<h1 align="center">X-CMD PKG</h1>

<p align="center">
  <b>把 600 个精选命令行工具装进你的终端 —— 无需 root，无需编译，装完即用，卸载即净</b>
  <br>
  <a href="https://x-cmd.com/pkg/">https://x-cmd.com/pkg</a>
</p>

<p align="center">
  <a href="https://github.com/x-cmd/pkg/stargazers">
    <img alt="stars" src="https://img.shields.io/github/stars/x-cmd/pkg?style=flat-square&label=stars&color=0969DA">
  </a>
  <img alt="pkg 版本" src="https://img.shields.io/github/v/release/x-cmd/pkg?label=pkg&labelColor=0969DA&color=0969DA">
  <a href="https://github.com/x-cmd/pkg/actions/workflows/test-smoke.yml">
    <img alt="冒烟测试" src="https://github.com/x-cmd/pkg/actions/workflows/test-smoke.yml/badge.svg">
  </a>
  <a href="https://github.com/x-cmd/pkg/actions/workflows/test-xbin.yml">
    <img alt="xbin 测试" src="https://github.com/x-cmd/pkg/actions/workflows/test-xbin.yml/badge.svg">
  </a>
  <img alt="许可证" src="https://img.shields.io/github/license/x-cmd/pkg?label=license&labelColor=107fbc&color=107fbc">
  <img alt="平台" src="https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Windows-107fbc?labelColor=107fbc">
</p>

<p align="center">
  <b>零配置试用：</b>
  <code>eval "$(curl https://get.x-cmd.com)"</code>
  →
  <code>x pkg update</code>
  →
  <code>x env use jq</code>
</p>

---

## 目录

- [60 秒上手](#60-秒上手)
- [能装什么](#能装什么)
- [和传统安装方式的差别](#和传统安装方式的差别)
- [每周三的冒烟测试](#每周三的冒烟测试)
- [资源包里有什么](#资源包里有什么)
- [版本历史](#版本历史)
- [生态](#生态)
- [许可证](#许可证)

---

## 60 秒上手

使用它**并不需要**克隆本仓库。装好 X-CMD，剩下的交给 `x pkg`：

```sh
# 1. 安装 X-CMD
eval "$(curl https://get.x-cmd.com)"

# 2. 刷新软件包目录（约 533 KB，带 sha512 校验）
x pkg update

# 3. 浏览可用软件包
x pkg ll

# 4. 安装并立即使用
x env use jq
```

下载源按网络环境自动切换：国内走阿里云 OSS，其他地区走 GitHub —— 不用手动配置。

安装之后，工具既能直接调用，也进入 PATH，已安装的软件包也随时可查可卸：

```sh
x jq --version        # 通过 X-CMD 直接调用
jq --version         # 执行 `x env use jq` 后即在 PATH 中
x env ls             # 列出已安装的全部软件包
x env unuse jq       # 卸载并回收空间
```

## 能装什么

`v0.1.3` 收录 **57 个分类下的 598 个软件包** —— 从 `rg`、`fd`、`jq` 这类日常命令，到 `claude-code`、
`codex`、`lazygit`、`k9s` 这类现代工具，都能一条命令装到本地，而且**只下载你要的那一个**。

你终端里那些老命令，都能换成现代版本：

| 系统自带 | x-cmd 一键装 | 好处 |
| --- | --- | --- |
| `grep` | `rg` | 更快，带颜色 |
| `find` | `fd` | 语法更顺 |
| `cat` | `bat` | 语法高亮 |
| `ls` | `eza` | 图标 + git 状态 |
| `ps` | `procs` | 彩色可排序 |
| `curl` | `httpie` | 人话语法 |
| `top` | `btop` | 图形化监控 |
| `git` | `lazygit` | 终端里的 GUI |

完整清单（含每个包的版本、来源与校验和）见 [软件包目录](https://x-cmd.com/pkg/)。

## 和传统安装方式的差别

| | `apt install` | `x env use` |
| --- | --- | --- |
| **权限** | 需要 root | 不需要 |
| **安装位置** | 写进系统目录 | 落在 `~/.x-cmd` |
| **依赖** | 连带拉一堆 | 只下这一个 |
| **卸载** | 要 sudo | `x env unuse` 即删 |

资源包本身是 [`dist/`](dist) 目录下的一份普通 `tar.gz`，**只含元数据** —— 真正的二进制文件仍然从各项目
自己的发布渠道下载；这份资源包告诉 `x pkg` 去哪里取、取哪个版本适配你的系统与架构、以及它的校验和
必须是多少。

## 每周三的冒烟测试

每个资源包发布前，都会在 Linux / macOS / Windows 上、在 `cn` 与 `internet` 两种地域下**实际运行**
每一个软件包：

- **3801 项检查**：3137 通过，495 失败，169 跳过 —— 整体通过率 **86.4%**（跳过的不计入分母）
- **7 组平台 × 地域组合**：`linux.x64.cn` 最高 92.5%，`darwin.arm64.cn` 最低 80.8%
- **逐包结果直接提交在 [`doc/`](doc)** —— 无需登录 CI，就能查到某个包在某平台上的状态

## 资源包里有什么？

<details>
<summary><b>展开 vX.Y.Z.tar.gz 的八个顶层目录</b></summary>

| 路径 | 内容 |
| --- | --- |
| `pkg/` | **软件包元数据** —— 资源包的核心。每个软件包一个目录，按分类组织。 |
| `install/` | **系统软件包索引** —— apt/dnf/apk/npm/pip/cargo/go 的包清单，供 `x install` 使用。 |
| `npm/` | npm 包名 → tarball 索引（`data.list`）。 |
| `pip/` | PyPI 包索引（`data.list`）。 |
| `luarocks/` | LuaRocks manifest 列表。 |
| `llmf/` | 本地大模型目录（14 个模型）。 |
| `cosmo/` | Cosmo / llamafile 模型目录。 |
| `se/` | `se` 搜索引擎快捷数据。 |

</details>

## 版本历史

<details>
<summary><b>展开版本列表</b></summary>

| 版本 | 软件包数 | 压缩包体积 | 首次发布 | 最近构建 |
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

更早的版本见 [Releases](https://github.com/x-cmd/pkg/releases)。

> 自 2023 年 6 月首次发布以来持续更新。一个版本在它是 X-CMD 默认解析的版本期间会持续「保持当前」，
> 随着软件包的新增与升级不断重新构建。`dist/` 中的压缩包始终是该版本的**最新构建**，因此上表中的软件包数
> 与体积反映的是最新构建，而非首次发布时的状态。

## 生态

| 项目 | 说明 |
| --- | --- |
| [x-cmd/x-cmd](https://github.com/x-cmd/x-cmd) | X-CMD shell 工具集本体 —— 300+ 个 POSIX shell 模块。 |
| [x-cmd-pkg/x-cmd-pkg](https://github.com/x-cmd-pkg/x-cmd-pkg) | 软件包定义仓库 —— 新软件包真正被编写的地方。 |
| [x-cmd-pkg/release](https://github.com/x-cmd-pkg/release) | 构建产物镜像（GitHub + Codeberg）。 |
| [x-cmd/get](https://github.com/x-cmd/get) | 官方安装脚本。 |
| [x-cmd.com](https://x-cmd.com/) | 官网与软件包目录。 |

> **这是资源包的分发仓库。** 软件包的定义在
> [`x-cmd-pkg/x-cmd-pkg`](https://github.com/x-cmd-pkg/x-cmd-pkg) 中编写和维护；
> 本仓库只存放构建产物、发布历史和 CI 测试报告。

## 许可证

Copyright 2021 Li Junhao (l@x-cmd.com)

基于 [Apache License, Version 2.0](LICENSE) 授权。
