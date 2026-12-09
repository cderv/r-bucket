![](https://github.com/cderv/r-bucket/workflows/Excavator/badge.svg)
# Scoop bucket for an R user

This repos contains some manifests I use to quickly install and update some applications useful for an R user that I don't find in any other bucket.

- [Apps in this bucket](#apps-in-this-bucket)
  - [RStudio IDE](#rstudio-ide)
    - [Daily versions](#daily-versions)
    - [Preview versions](#preview-versions)
    - [Released versions](#released-versions)
    - [Branched versions](#branched-versions)
  - [Positron](#positron)
    - [Site-available versions](#site-available-versions)
    - [Prereleases (Monthly build)](#prereleases-monthly-build)
    - [Dailies (Nightly build)](#dailies-nightly-build)
  - [TinyTeX - Tex Live distribution](#tinytex---tex-live-distribution)
  - [R](#r)
    - [R devel](#r-devel)
    - [rig - R Installation Manager](#rig---r-installation-manager)
    - [R release and old releases](#r-release-and-old-releases)
    - [rv - new R package installer](#rv---new-r-package-installer)
    - [uvr - fast R package and project manager](#uvr---fast-r-package-and-project-manager)
    - [ir - self-describing R scripts runner](#ir---self-describing-r-scripts-runner)
  - [Quarto CLI](#quarto-cli)
    - [Stable version](#stable-version)
    - [Pre-release version](#pre-release-version)
    - [Switching between stable and pre-release](#switching-between-stable-and-pre-release)
  - [Quarto Versions Manager - QVM](#quarto-versions-manager---qvm)
    - [Should I install `quarto` using `qvm` or install `quarto` with scoop directly ?](#should-i-install-quarto-using-qvm-or-install-quarto-with-scoop-directly-)
  - [q2 (Quarto 2)](#q2-quarto-2)
    - [Nightly version](#nightly-version)
  - [Sass migrator](#sass-migrator)
  - [air](#air)
  - [jarl](#jarl)
  - [Ark](#ark)
  - [ggsql](#ggsql)
  - [arf](#arf)
  - [arity](#arity)
  - [Chrome Headless Shell](#chrome-headless-shell)
  - [AI & Developer Tools](#ai--developer-tools)
    - [GitHub MCP Server](#github-mcp-server)
    - [Beads](#beads)
    - [Beads Task-Issue Tracker](#beads-task-issue-tracker)
    - [beads-viewer](#beads-viewer)
    - [beads-rust](#beads-rust)
    - [braid](#braid)
    - [beans](#beans)
    - [roborev](#roborev)
    - [dcg](#dcg)
    - [kata](#kata)
    - [msgvault](#msgvault)
    - [AgentsView](#agentsview)
    - [AgentsView Desktop](#agentsview-desktop)
    - [docbank](#docbank)
    - [kenn-forge](#kenn-forge)
    - [rtk](#rtk)
    - [ollama](#ollama)
  - [mq](#mq)
  - [rsvg-convert](#rsvg-convert)
  - [Productivity & Time Management](#productivity--time-management)
    - [Entracte](#entracte)
    - [Cairn](#cairn)
  - [Editors & Productivity](#editors--productivity)
    - [octarine](#octarine)
  - [Utilities](#utilities)
    - [delve](#delve)
    - [pstree](#pstree)
    - [tree](#tree)
    - [fq](#fq)
    - [py.exe](#pyexe)
    - [chezmoi-modify-manager](#chezmoi-modify-manager)
    - [verapdf-docker](#verapdf-docker)
    - [just-lsp](#just-lsp)
  - [Password Managers](#password-managers)
    - [Proton Pass CLI](#proton-pass-cli)
    - [Dashlane CLI](#dashlane-cli)
  - [Cloud & Infrastructure](#cloud--infrastructure)
    - [OVHcloud CLI](#ovhcloud-cli)
- [To install scoop](#to-install-scoop)
- [Add this scoop bucket](#add-this-scoop-bucket)
- [Install an app](#install-an-app)
- [List installed apps](#list-installed-apps)
- [Update an app](#update-an-app)
- [Uninstall an app](#uninstall-an-app)
- [check if a tools is found in PATH](#check-if-a-tools-is-found-in-path)

## Apps in this bucket

Below is a list of the app available through this bucket. This can also be found in [scoop.sh Apps listing](https://scoop.sh/#/apps?q=%22https%3A%2F%2Fgithub.com%2Fcderv%2Fr-bucket%22&o=false). 

### RStudio IDE 

#### Daily versions

* `rstudio-daily`: RStudio daily (installer-less) - Synced from https://dailies.rstudio.com/
* `rstudio-pro-daily`: RStudio Pro daily (installer-less) - Synced from https://dailies.rstudio.com/

#### Preview versions

* `rstudio-preview`: RStudio Preview (installer-less) - Synced from https://rstudio.com/products/rstudio/download/preview/
* `rstudio-pro-preview`: RStudio Pro Preview (installer-less) - Synced from https://rstudio.com/products/rstudio/download/preview/

#### Released versions

* `rstudio-release`: RStudio released version (installer-less) - Synced from https://rstudio.com/products/rstudio/download/
* `rstudio-pro-release`: RStudio Pro release version (installer-less) - Synced from https://rstudio.com/products/rstudio/download/

#### Branched versions

Only available in this bucket on the Open Source version. 
Synced from https://dailies.rstudio.com/rstudio/

* `rstudio-1.2`: RStudio 1.2 (installer-less) - Freezed to last available 1.2 version
* `rstudio-1.3`: RStudio 1.3 (installer-less) - Freezed to last available 1.3 version
* `rstudio-1.4`: RStudio 1.3 (installer-less) - Freezed to last available 1.4 version (Ghost Orchid)
* `rstudio-2022.02`: RStudio 2022.02 (installer-less) - Last available version for Prairie Trillium branch
* `rstudio-2022.07`: RStudio 2022.06 (installer-less) - Last available version for Spotted Wakerobin branch
* `rstudio-2022.12`: RStudio 2022.12 (installer-less) - Last available version for Elsbeth Geranium branch
* `rstudio-2023.03`: RStudio 2023.03 (installer-less) - Last available version for Cherry Blossom branch
* `rstudio-2023.06`: RStudio 2023.06 (installer-less) - Last available version for Mountain Hydrangea branch
* `rstudio-2023.09`: RStudio 2023.09 (installer-less) - Last available version for Desert Sunflower branch
* `rstudio-2023.12`: RStudio 2023.12 (installer-less) - Last available version for Ocean Storm branch
* `rstudio-2024.04`: RStudio 2024.04 (installer-less) - Last available version for Desert Chocolate Cosmos branch


### Positron 

Positron (<https://github.com/posit-dev/positron>) is :

- a next-generation data science IDE built by Posit PBC
- An extensible, polyglot tool for writing code and exploring data
- A familiar environment for reproducible authoring and publishing

> [!IMPORTANT]
> Positron is an early stage project under active development and may [not yet be a good fit for you](https://github.com/posit-dev/positron/wiki#is-positron-for-me) !

#### Site-available versions

This is the version offered to be downloaded at <https://positron.posit.co/download.html>. It will be available in PATH as `positron`.

```powershell

````powershell
# using r-bucket as in `scoop bucket add r-bucket https://github.com/cderv/r-bucket.git` when installing bucket
scoop install r-bucket/positron
````

#### Prereleases (Monthly build)

This version can't be used at the same time as the other positron pre-release install above as it will be available in PATH as `positron` also.
It follows version published at `https://cdn.posit.co/positron/prereleases/` 

```powershell
scoop install positron-prerelease
```

#### Dailies (Nightly build)

This version is the build pushed daily. It can be installed and use at the same time of other positron version, as it will be available in PATH as `positron-daily`.
It follows version published at `https://cdn.posit.co/positron/dailies/`

```powershell
scoop install positron-daily
```

### TinyTeX - Tex Live distribution
> Experimental - this could still change

3 binaries are available from [tinytex-releases](https://github.com/rstudio/tinytex-releases) but only one can be installed at the same time. That is because a _shim_ for `tlmgr` command is added to _scoop_ and available to PATH, and that would be overriden. (And honestly, you only need one). 

* `tinytex` contains [several tex packages already installed](https://github.com/rstudio/tinytex/blob/master/tools/pkgs-custom.txt) that are the main one used by Rmarkdown. If you are an R user we recommand this one. 
* `tinytex-min` is infra-only and contains only Tex Live with no package installed. Use this one if you want only Tex Live for Windows using [TinyTeX distribution](https://yihui.org/tinytex/) without the selected packages, for CI workflow for example. 
* `tinytex-extra` contains some extra packages installed compare to `tinytex`.
* `tinitex` (experimental) is an intelligent LaTeX compilation binary that orchestrates multiple compilation passes with TinyTeX or TeX Live.

See full documentation at https://yihui.org/tinytex/ and about the releases at https://github.com/rstudio/tinytex-releases#scoop-package

The binaries are synced from https://github.com/rstudio/tinytex-releases/releases

### R 

#### R devel

You can install R devel for Windows using this bucket containing the `r-devel` app. The version will be synced to https://cran.r-project.org/bin/windows/base/rdevel.html and you will always have the last available r-devel version, tracked by the version notation like r79818 for the current development snapshot of R. As any other app, a new version will be checked for daily. 

This scoop installed app will behave like with the apps in the _Versions_ bucket (https://github.com/ScoopInstaller/Versions): You can have several versions of R installed with scoop but only one in use. You will have to use [`scoop reset`](https://scoop-docs.now.sh/docs/misc/Switching-Ruby-and-Python-Versions.html#scoop-reset) to switch between installed versions.

```powershell
# from this bucket
scoop install r-devel
rterm --version # r-devel

# from the main bucket
scoop install r-release
rterm --version # r current release

# switching back to use r-devel
scoop reset r-devel
rterm --version # r-devel
```

#### rig - R Installation Manager

rig, the R Installation Manager, (https://github.com/r-lib/rig) is a tool to install, remove, configure R versions. 

This bucket contains the manifest to install and update easily the [rig CLI](https://github.com/r-lib/rig/releases) for Windows. 

```powershell
# install
scoop install rig

# update
scoop update rig
```

The manifest installs rig's portable zip build (x64 and arm64), not the system installer, so installing rig itself needs no admin rights. We recommend rig's [user mode](https://rig.r-lib.org/admin-vs-user-mode.html), which keeps R in your user profile without UAC prompts, in line with Scoop's no-admin approach. `scoop install rig` prints the setup steps (switching to user mode, `PATH`, updates, tab completion).

Using `rig`, you can then install and manage any R versions. See `rig help` for details.

##### Nightly version

`rig-nightly` follows the [nightly build](https://github.com/r-lib/rig/releases/tag/nightly) of `main`. These builds are unsigned and not meant for production use. Upstream replaces the previous nightly on each build, so only the latest one can be installed.

`rig` and `rig-nightly` both make the `rig` binary available in PATH. Only one can be used at the same time. To switch between them:

```powershell
scoop install rig-nightly
rig --version # e.g RIG -- The R Installation Manager 0.12.0-alpha.20261207.gdcdaa7c

# Switching back to stable
scoop reset rig

# Switching again to nightly
scoop reset rig-nightly
```

##### Pre-release version

`rig-prerelease` follows the latest non-nightly prerelease of rig (currently [0.12.0-alpha](https://github.com/r-lib/rig/releases/tag/v0.12.0-alpha)), not the nightly. Some pre-releases ship only the installer build, so this manifest extracts it without running it: no admin rights are needed to install rig itself.

`rig`, `rig-nightly` and `rig-prerelease` all make the `rig` binary available in PATH. Only one can be used at the same time. To switch:

```powershell
scoop install rig-prerelease
rig --version # e.g. RIG -- The R Installation Manager 0.12.0-alpha

# Switching to nightly or back to stable
scoop reset rig-nightly # or: scoop reset rig

# Switching again to the pre-release
scoop reset rig-prerelease
```

#### R release and old releases

If you prefer installing R versions with scoop, you can can 

- install R current release.

```powershell
scoop install r-release
```

- or install a previous release

```powershell
scoop install r-release@3.5.2
```

You can then switch between R versions (including r-devel - see below) using 

```powershell
scoop reset r-release
scoop reset r-release@3.5.2
```

[R Installation Manager (RIM)](#r-installation-manager-rim), installable from this bucket too, is a better tool for installing R versions.

#### rv - new R package installer

rv is a new way to manage and install your R packages in a reproducible, fast, and declarative way. See <https://github.com/A2-ai/rv>

```powershell
# install
scoop install rv

# update
scoop update rv
```

#### uvr - fast R package and project manager

[uvr](https://github.com/nbafrank/uvr) is a fast R package and project manager, written in Rust — the R equivalent of `uv` for Python. It provides a `uvr.toml` manifest, a `uvr.lock` lockfile, per-project isolated package libraries, and built-in R version management, installing packages from pre-built P3M binaries by default. See the [documentation](https://nbafrank.github.io/uvr/) for details.

```powershell
# install
scoop install uvr

# update
scoop update uvr
```

#### ir - self-describing R scripts runner

[ir](https://github.com/r-lib/ir) runs R scripts and renders Quarto documents using runtime requirements (packages, R version) declared right in the file, resolving them with `pak`/`renv`/`rig` into a cached library. It also ships `rx`, a tool to run or install command-line executables provided by R packages. See the [announcement blog post](https://opensource.posit.co/blog/2026-07-23_ir-0-1-0/) and [documentation](https://r-lib.github.io/ir/) for details.

```powershell
# install
scoop install ir

# update
scoop update ir
```

### Quarto CLI

Quarto (https://quarto.org/) is an open-source scientific and technical publishing system built on Pandoc. Quarto documents are authored using markdown, an easy to write plain text format.

This bucket contains the manifests to install and update easily the [quarto CLI](https://github.com/quarto-dev/quarto-cli/releases) for Windows for stable versions and pre-release versions.

#### Stable version

```powershell
# install
scoop install quarto

# update
scoop update quarto
```

You can also install and manage Quarto using [Quarto Versions Manager - qvm](#quarto-versions-manager---qvm)

#### Pre-release version

```powershell
scoop install quarto-prerelease

scoop update quarto-prerelease
```

#### Switching between stable and pre-release

`quarto` and `quarto-prerelease` will both make `quarto` binary available in PATH. Only one version can be used at the same time. To switch between version use the following: 

```powershell
scoop install quarto
quarto --version # e.g 1.0.35

# installing second
scoop install quarto-prerelease
quarto --version # e.g 1.1.3

# Switching back to stable
scoop reset quarto
quarto --version # e.g 1.0.35

# Switching again to pre-release
scoop reset quarto-prerelease
quarto --version # e.g 1.1.3
```

### Quarto Versions Manager - QVM

[Quarto Version Manager](https://github.com/dpastoor/qvm) is a CLI tools that allows to manage and switch between versions of Quarto easily. 

This bucket contains the manifest to install and update easily the [qvm releases](https://github.com/dpastoor/qvm/releases) for Windows.

#### Should I install `quarto` using `qvm` or install `quarto` with scoop directly ?

QVM is aimed toward developers using Quarto that quickly needs to switch between versions. For only installing quarto and staying up to date, install [quarto](#quarto-cli) directly from this bucket will be enough. **It is not recommended to have both installed**.

```powershell
# install
scoop install qvm

# update
scoop update qvm
```

### q2 (Quarto 2)

[q2](https://github.com/quarto-dev/q2) is a Rust implementation of the next version of [Quarto](https://quarto.org). The goal is to replace parts of the TypeScript/Deno runtime with a unified Rust implementation.

> [!WARNING]
> q2 is **highly experimental** and not yet ready for production use. Release binaries exist so the team and early testers don't need a full Rust + Node toolchain. All APIs should be considered unstable and may completely change.

```powershell
# install
scoop install q2

# update
scoop update q2
```

#### Nightly version

`q2-nightly` follows the [nightly build](https://github.com/quarto-dev/q2/releases/tag/nightly) of `main`. Upstream replaces the previous nightly on each build, so only the latest one can be installed.

`q2` and `q2-nightly` both make the `q2` binary available in PATH. Only one can be used at the same time. To switch between them:

```powershell
scoop install q2-nightly
q2 --version # e.g 0.36.0-nightly.20261022

# Switching back to stable
scoop reset q2

# Switching again to nightly
scoop reset q2-nightly
```

### Sass migrator

[Sass Migrator](https://github.com/sass/migrator) is a CLI tool to help migrate old to new syntax.

The Sass migrator automatically updates stylesheets that use deprecated behavior to the latest and greatest Sass features. 

See documentation on main website: https://sass-lang.com/documentation/cli/migrator/

```powershell
# install
scoop install sass-migrator

# update
scoop install sass-migrator
```

### air

[air](https://github.com/posit-dev/air) is an R formatter and language server, written in Rust.
**air is currently in alpha. Expect breaking changes both in the API and in formatting results.**

As `air` is also a tool available in other scoop bucket, it needs to be namespaced to be installed

```powershell
# install
# using r-bucket as in `scoop bucket add r-bucket https://github.com/cderv/r-bucket.git` when installing bucket
scoop install r-bucket/air

# update
scoop install air
```

### jarl

[jarl](https://jarl.etiennebacher.com/) is a fast linter for R: it does static code analysis to search for programming errors, bugs, and suspicious patterns of code. Built on Air, it performs rapid code quality checks and provides automatic fixes when possible.

```powershell
# install
scoop install jarl

# update
scoop update jarl
```

### Ark

[Ark](https://github.com/posit-dev/ark) is an R kernel for Jupyter applications. It provides an R-backed kernel to run R code inside Jupyter notebooks and other Jupyter frontends. See the upstream project for full details and usage instructions.

```powershell
# install 
# using r-bucket as in `scoop bucket add r-bucket https://github.com/cderv/r-bucket.git` when installing bucket
scoop install r-bucket/ark

# update
scoop update ark
```

### ggsql

[ggsql](https://ggsql.org) is a SQL extension for declarative data visualization based on the Grammar of Graphics. It ships with a Jupyter kernel (`ggsql-jupyter`) so charts can be authored directly in notebooks. See the [project GitHub](https://github.com/posit-dev/ggsql) for docs and examples.

```powershell
# install
scoop install ggsql

# update
scoop update ggsql
```

After installing, run `ggsql-jupyter --install` to register the Jupyter kernel (see upstream docs for details).

### arf

[arf](https://github.com/eitsupi/arf) is an Alternative R Frontend — a modern R console written in Rust.

> [!WARNING]
> arf is under active development. Check the [project README](https://github.com/eitsupi/arf) for current status.

```powershell
# install
scoop install arf

# update
scoop update arf
```

### arity

[arity](https://github.com/jolars/arity) is a language server, formatter, and linter for R, written in Rust. See the [documentation](https://arity.cc) for setup and usage.

```powershell
# install
scoop install arity

# update
scoop update arity
```

### Chrome Headless Shell

`chrome-headless-shell` is a new binary based on old chrome headless mode, dedicated to screenshoting, pdf printing or web-scraping. See more at <https://developer.chrome.com/blog/chrome-headless-shell>.

```powershell
# install
# using r-bucket as in `scoop bucket add r-bucket https://github.com/cderv/r-bucket.git` when installing bucket
scoop install r-bucket/chrome-headless-shell

# update
scoop install chrome-headless-shell
```

### AI & Developer Tools

Tools for AI coding assistants, issue tracking, and automated code review.

#### GitHub MCP Server

[GitHub MCP Server](https://github.com/github/github-mcp-server) is a Model Context Protocol (MCP) server for interacting with GitHub. It allows AI assistants and other tools to interact with GitHub repositories, issues, pull requests, and more through a standardized protocol.

```powershell
scoop install github-mcp-server
scoop update github-mcp-server
```

#### Beads

> [!WARNING]
> Beads is experimental software under active development. Currently supports solo workflows only.

[Beads](https://github.com/steveyegge/beads) is a graph-based issue tracker designed for AI coding agents. It provides long-term memory and task planning by organizing work as interconnected issues tracked in git.

```powershell
scoop install beads
scoop update beads
```

The binary is available as `bd`. See the [project README](https://github.com/steveyegge/beads#readme) for setup instructions (`bd init`), agent integration, and usage details.

#### Beads Task-Issue Tracker

[Beads Task-Issue Tracker](https://github.com/w3dev33/beads-task-issue-tracker) is a lightweight desktop app for managing Beads issues outside your IDE. Built with Tauri, it provides a GUI for browsing and managing beads issues. Requires the `bd` CLI (installed automatically as a dependency).

```powershell
scoop install beads-task-issue-tracker
scoop update beads-task-issue-tracker
```

#### beads-viewer

[beads-viewer](https://github.com/Dicklesworthstone/beads_viewer) is a graph-aware TUI for the Beads issue tracker. It provides an interactive terminal interface for browsing and navigating issues and their dependencies.

```powershell
scoop install beads-viewer
scoop update beads-viewer
```

#### beads-rust

[beads-rust](https://github.com/Dicklesworthstone/beads_rust) is a fast Rust port of Beads, a local-first issue tracker for git repositories. It stores issues in SQLite with JSONL export for git-friendly collaboration.

> [!NOTE]
> This is a separate implementation from [Beads](#beads). Both provide similar functionality but beads-rust (binary: `br`) is written in Rust while Beads (binary: `bd`) is written in Go.

```powershell
scoop install beads-rust
scoop update beads-rust
```

#### braid

> [!WARNING]
> braid is experimental software under active development. APIs and storage format may change without notice.

[braid](https://github.com/cscheid/braid) is an automerge-centric issue tracker for LLM agents. It stores issues locally and uses automerge CRDTs for conflict-free collaboration.

```powershell
scoop install braid
scoop update braid
```

#### beans

[beans](https://github.com/hmans/beans) is a CLI-based, flat-file issue tracker that stores issues as Markdown files. It includes a TUI and GraphQL query support for AI agent integration.

```powershell
scoop install beans
scoop update beans
```

#### roborev

[roborev](https://github.com/roborev-dev/roborev) is a background agent that reviews your git commits autonomously while you work. It provides both CLI and TUI interfaces. See the [project README](https://github.com/roborev-dev/roborev#readme) for setup and usage.

```powershell
scoop install roborev
scoop update roborev
```

**Skills for Claude Code / Codex:** roborev includes optional skills that integrate with Claude Code and Codex. After installing roborev, run `roborev skills install` to add them. When updating via Scoop, skills are automatically updated to match the new version.

#### dcg

[dcg](https://github.com/Dicklesworthstone/destructive_command_guard) is a hook for AI coding agents that intercepts and blocks destructive shell commands (`rm -rf`, `git reset --hard`, `DROP TABLE`, etc.) before they execute. It supports Claude Code, Codex CLI, Gemini CLI, GitHub Copilot CLI, Cursor, and several other agents through a modular system of 50+ security rule packs, with Windows-specific protections (`Remove-Item -Recurse`, `format`, `vssadmin delete shadows`, etc.) enabled by default.

> [!NOTE]
> dcg's license is MIT with an added rider restricting use by OpenAI, Anthropic, their affiliates, and anyone acting under their direction. See the [LICENSE](https://github.com/Dicklesworthstone/destructive_command_guard/blob/main/LICENSE) for details.

```powershell
scoop install dcg
scoop update dcg
```

**First-time setup:** After installing, run `dcg install` to configure hooks for the AI coding agents detected on your machine. Use `scoop update dcg` to update — not `dcg update`, which re-runs dcg's own installer outside Scoop's app directory.

#### msgvault

> [!WARNING]
> msgvault is pre-alpha software. APIs, storage format, and CLI flags may change without notice.

[msgvault](https://www.msgvault.io/) archives email and chat messages for offline search, analytics, and AI-powered queries over your full message history. Built by Wes McKinney (creator of pandas) and powered by DuckDB. See the [announcement blog post](https://wesmckinney.com/blog/announcing-msgvault).

Currently supports Gmail, with other messaging platforms planned.

```powershell
scoop install msgvault
scoop update msgvault
```

OAuth setup requires a Google Cloud project with Gmail API enabled. See the [Setup Guide](https://msgvault.io/guides/oauth-setup/) for instructions.

#### AgentsView

[AgentsView](https://www.agentsview.io/) is a fast local viewer for AI coding agent sessions (Claude Code, Codex, Gemini CLI) with analytics dashboard and full-text search. Built by Wes McKinney. See the [project README](https://github.com/kenn-io/agentsview#readme) for details.

```powershell
scoop install agentsview
scoop update agentsview
```

#### AgentsView Desktop

The desktop app (experimental) provides a Tauri-based GUI for browsing agent sessions. It bundles the CLI as a sidecar. Installed portably via NSIS extraction — no admin required.

```powershell
scoop install agentsview-desktop
scoop update agentsview-desktop
```

> [!NOTE]
> The built-in Tauri auto-updater is disabled automatically (`AGENTSVIEW_DESKTOP_AUTOUPDATE=0`) to avoid conflicts with Scoop-managed updates. The environment variable is removed on uninstall. For the CLI only, install `agentsview` instead.

#### docbank

> [!WARNING]
> docbank is alpha software (pre-1.0). Keep independent copies of irreplaceable material and verify backups before relying on them.

[docbank](https://docbank.ai) is a local-first system of record for documents (PDFs, images, text files, etc.) for you and your agents.

```powershell
scoop install docbank
scoop update docbank
```

#### kenn-forge

[kenn-forge](https://forge.kenn.io/) is a local-first maintainer console with built-in agent workspaces: triage PRs, issues, and CI across GitHub, GitLab, Forgejo, and Gitea, then turn any item into a worktree session running your coding agent. See the [project GitHub](https://github.com/kenn-io/forge) for details.

```powershell
scoop install kenn-forge
scoop update kenn-forge
```

#### kata

[kata](https://www.katatracker.com) is a local-first issue tracker designed for AI-assisted software work. It provides an agent-friendly CLI and a human-facing TUI, storing issues locally in your repository.

```powershell
scoop install kata
scoop update kata
```

#### rtk

[rtk](https://github.com/rtk-ai/rtk) (Rust Token Killer) is a CLI proxy that reduces LLM token consumption by 60-90% on common dev commands. It sits between an AI agent and the shell, filtering and compressing command output before it reaches the LLM context.

```powershell
scoop install rtk
scoop update rtk
```

After installing, run `rtk init --global` to set up the Claude Code hook for automatic token reduction.

#### ollama

[ollama](https://github.com/ollama/ollama) lets you run large language models locally. Supports Llama, Mistral, Gemma, and many other models.

```powershell
scoop install ollama
scoop update ollama
```

### mq

[mq](https://mqlang.org/) is a jq-like CLI for Markdown processing. It queries, filters, and transforms Markdown documents using familiar jq-style syntax. Useful for LLM workflows, documentation management, and content analysis. See the [documentation](https://mqlang.org/docs/) for the full query language reference.

```powershell
# Core CLI - query, filter, and transform Markdown
scoop install mq

# Language Server for IDE integration
scoop install mq-lsp

# Terminal UI - interactive Markdown exploration
scoop install mq-tui

# Syntax and semantic checker for .mq files
scoop install mq-check

# Debugger (experimental)
scoop install mq-dbg

# Web crawler - converts HTML pages to Markdown
scoop install mqcr

# MCP server - Markdown/HTML processing for AI assistants
scoop install mq-mcp

# Terminal Markdown editor with WYSIWYG rendering and LSP support
scoop install mq-edit

# Markdown renderer with syntax highlighting and rich text formatting
scoop install mq-view
```

With `mq` v0.5.14+, `mq tui file.md` finds `mq-tui` on PATH automatically. A [VS Code extension](https://marketplace.visualstudio.com/items?itemName=harehare.mq-lang) (`mq-lang`) is also available for syntax highlighting and LSP integration.

### rsvg-convert

[rsvg-convert](https://wiki.gnome.org/Projects/LibRsvg) is a command-line tool for rendering SVG files to various formats (png, ps, pdf, xml, jpg, gif, tiff, wmf, emf, ico). This bucket provides the official GNOME librsvg build from SourceForge.

```powershell
# install - official GNOME librsvg build (32-bit)
scoop install rsvg-convert

# update
scoop update rsvg-convert
```

For users who need 64-bit builds or more recent versions, an alternative build is also available:

```powershell
# install - miyako build with 64-bit support
scoop install rsvg-convert-miyako

# update
scoop update rsvg-convert-miyako
```

### Productivity & Time Management

Two desktop apps by [Dr. Mowinckel](https://github.com/drmowinckels), built outside her usual R stack — see her blog post [Outside My Stack: Building Entracte and Cairn With Claude](https://drmowinckels.io/blog/2026/outside-my-stack/) for the full story.

#### Entracte

[Entracte](https://entracte.drmowinckels.io/) is a cross-platform break reminder app — it lives in your menu bar / tray and nudges you to take breaks, with meeting/camera awareness, multi-monitor support, and a daily screen-time budget. Free and open source (Apache 2.0), with an optional paid Supporter pack for personalisation extras.

```powershell
scoop install entracte
scoop update entracte
```

> [!NOTE]
> Windows builds are currently unsigned — SmartScreen will show an "unknown publisher" warning on first launch. Click "More info" then "Run anyway" to proceed.

#### Cairn

[Cairn](https://cairn.drmowinckels.io/) is a quiet, local-first time tracker — no accounts, no cloud, no telemetry. It passively watches your work signals (IDE folder, git branch, browser domain, calendar) and uses user-defined rules to assign time to projects automatically.

```powershell
scoop install cairn
scoop update cairn
```

> [!NOTE]
> Cairn is in its first public beta (`0.0.X`). Windows build is unsigned.

### Editors & Productivity

#### octarine

[octarine](https://octarine.app) is a private, Markdown-based note-taking app focused on speed, simplicity, and data ownership.

```powershell
scoop install octarine
scoop update octarine
```

### Utilities

General-purpose CLI utilities.

#### delve

[delve](https://github.com/go-delve/delve) is a debugger for the Go programming language. It provides a simple, full-featured debugging interface for Go programs.

```powershell
scoop install delve
scoop update delve
```

The binary is available as `dlv`. See the [project documentation](https://github.com/go-delve/delve/tree/master/Documentation) for usage.

#### pstree

[pstree](https://github.com/n8tb1t/Tree) lists directory contents in a tree-like format with colorization and many display options.

```powershell
scoop install pstree
scoop update pstree
```

#### tree

[tree](https://sourceforge.net/projects/gnuwin32/) is a recursive directory listing program that produces a depth-indented listing of files.

```powershell
scoop install tree
scoop update tree
```

#### fq

[fq](https://github.com/wader/fq) is a tool, language and set of decoders for inspecting and querying binary data, similar to jq for JSON.

```powershell
scoop install fq
scoop update fq
```

#### py.exe

[py.exe](https://docs.python.org/3/using/windows.html#launcher) is the Python launcher for Windows. It aids in locating and executing different Python versions installed on the system.

```powershell
scoop install py.exe
scoop update py.exe
```

#### chezmoi-modify-manager

[chezmoi-modify-manager](https://vorpalblade.github.io/chezmoi_modify_manager/) is an addon for chezmoi that handles settings files containing a mix of settings and state, with support for INI-style files.

```powershell
scoop install chezmoi-modify-manager
scoop update chezmoi-modify-manager
```

#### verapdf-docker

[verapdf-docker](https://verapdf.org/) is a Docker wrapper for veraPDF PDF validation, for use with Quarto PDF output validation.

```powershell
scoop install verapdf-docker
scoop update verapdf-docker
```

#### just-lsp

[just-lsp](https://github.com/terror/just-lsp) is a language server for [just](https://github.com/casey/just), the command runner. Provides completions, hover docs, jump to definition, diagnostics, rename, references, and formatting for justfiles.

```powershell
scoop install just-lsp
scoop update just-lsp
```

### Password Managers

#### Proton Pass CLI

[Proton Pass CLI](https://proton.me/pass/download) is the command-line interface for Proton Pass, allowing you to access your vault from the terminal, servers, and CI/CD pipelines.

```powershell
scoop install proton-pass-cli
scoop update proton-pass-cli
```

#### Dashlane CLI

[Dashlane CLI](https://cli.dashlane.com/) lets you access your Dashlane secrets from the terminal, servers, and CI/CD pipelines.

```powershell
scoop install dashlane-cli
scoop update dashlane-cli
```

### Cloud & Infrastructure

#### OVHcloud CLI

[OVHcloud CLI](https://github.com/ovh/ovhcloud-cli) is a unified command-line interface for managing OVHcloud products and services. It enables automation, provisioning, and lookups across OVHcloud infrastructure.

```powershell
scoop install ovhcloud-cli
scoop update ovhcloud-cli
```

## To install scoop

See https://github.com/lukesampson/scoop

## Add this scoop bucket

```powershell
scoop bucket add r-bucket https://github.com/cderv/r-bucket.git
```

## Install an app

```powershell
scoop install rstudio-daily
scoop install TinyTeX
```

You can also namespace app in this bucket if there is a conflict

```powershell	
# using r-bucket as in `scoop bucket add r-bucket https://github.com/cderv/r-bucket.git` when installing bucket
scoop install r-bucket/air
```

## List installed apps

```powershell
scoop list
```

## Update an app

```powershell
# fetch update info
scoop update
# see outdated apps
scoop status
# update one app
scoop update rstudio-daily
# update all 
scoop update *
```

## Uninstall an app

```powershell
scoop uninstall rstudio-daily
```

## check if a tools is found in PATH 

```powershell
scoop which tlmgr
```
