> [!WARNING]
> **Retired on 2026-12-24.** Alpheus is no longer maintained. It can flag working code, such as
> normal CLI output and paths in test fixtures, and it selects those findings for removal by
> default. If you still use it, check every selected finding before you purge.

<div align="center">

# Alpheus

<img src="docs/media/mark.svg" width="56" alt="">

**Catch debug leftovers before you commit.**

[Install](#install) · [Documentation](https://alpheus.aranea.dev/)

[![Release](https://img.shields.io/github/v/release/AraneaDev/alpheus?label=release)](https://github.com/AraneaDev/alpheus/releases)
[![CI](https://img.shields.io/github/actions/workflow/status/AraneaDev/alpheus/ci.yml?label=CI)](https://github.com/AraneaDev/alpheus/actions/workflows/ci.yml)
[![Tests](https://img.shields.io/badge/tests-235%20passing-2b8a3e)](test/)
[![License](https://img.shields.io/github/license/AraneaDev/alpheus?label=license&color=yellow)](./LICENSE)
[![Language](https://img.shields.io/github/languages/top/AraneaDev/alpheus)](https://github.com/AraneaDev/alpheus)
[![Last commit](https://img.shields.io/github/last-commit/AraneaDev/alpheus?label=last%20commit)](https://github.com/AraneaDev/alpheus/commits/main)
[![Platform](https://img.shields.io/badge/tested%20on-Linux%20%7C%20macOS-364fc7)](https://github.com/AraneaDev/alpheus/actions/workflows/ci.yml)
[![Conventional Commits](https://img.shields.io/badge/commits-conventional-fe5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org/)
![Status](https://img.shields.io/badge/status-retired-868e96)

</div>

Alpheus checks a Git working tree for debug prints, scratch files and other leftovers. Review a proposed removal beside the code it would change.

![A list of findings beside a proposed deletion](docs/images/tui.svg)

## Install

Requires Bun 1.1+ and Git 2.25+.

The Claude Code plugin is no longer listed in the Aranea marketplace. The last release of the CLI still installs from GitHub.

**Upgrading an existing global Bun installation?** Run `bun remove -g alpheus` first. Installing a new Git tag over an older one can leave the old executable in place. Your repository backups stay in `.alpheus/backups/`.

<!-- x-release-please-start-version -->
```bash
bun install -g github:AraneaDev/alpheus#v1.0.0
```
<!-- x-release-please-end -->

If you still have the plugin, [remove it from Claude Code](docs/install.md#remove-the-plugin).

## Try a review

Run `alpheus demo` to explore a sample. In your own checkout, run `alpheus check` to see the file, line and reason for each finding. A finding can be intentional. Check the surrounding code before you remove it.

[Review changes and restore backups](docs/review.md) · [Finding types](docs/findings.md)

[License](LICENSE) · [Changelog](CHANGELOG.md)
