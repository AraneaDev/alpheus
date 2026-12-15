<div align="center">

# Alpheus

<img src="docs/media/mark.svg" width="56" alt="">

**Catch debug leftovers before you commit.**

[Install](#install) · [Documentation](https://alpheus.aranea.dev/) · [Tool page](https://aranea.dev/tools/alpheus)

[![Release](https://img.shields.io/github/v/release/AraneaDev/alpheus?label=release)](https://github.com/AraneaDev/alpheus/releases)
[![Tool page](https://img.shields.io/badge/tool%20page-aranea.dev-0b7285)](https://aranea.dev/tools/alpheus)
[![CI](https://img.shields.io/github/actions/workflow/status/AraneaDev/alpheus/ci.yml?label=CI)](https://github.com/AraneaDev/alpheus/actions/workflows/ci.yml)
[![Tests](https://img.shields.io/badge/tests-235%20passing-2b8a3e)](test/)
[![License](https://img.shields.io/github/license/AraneaDev/alpheus?label=license&color=yellow)](./LICENSE)
[![Language](https://img.shields.io/github/languages/top/AraneaDev/alpheus)](https://github.com/AraneaDev/alpheus)
[![Last commit](https://img.shields.io/github/last-commit/AraneaDev/alpheus?label=last%20commit)](https://github.com/AraneaDev/alpheus/commits/main)
[![Platform](https://img.shields.io/badge/tested%20on-Linux%20%7C%20macOS-364fc7)](https://github.com/AraneaDev/alpheus/actions/workflows/ci.yml)
[![Conventional Commits](https://img.shields.io/badge/commits-conventional-fe5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org/)
[![Status](https://img.shields.io/badge/status-released-2b8a3e)](#install)

</div>

Alpheus checks a Git working tree for debug prints, scratch files and other leftovers. Review a proposed removal beside the code it would change.

![A list of findings beside a proposed deletion](docs/images/tui.svg)

## Install

Requires Bun 1.1+ and Git 2.25+.

<!-- aranea-install:start -->
Install from the Aranea marketplace:

```sh
claude plugin marketplace add https://github.com/AraneaDev/aranea-marketplace
claude plugin install alpheus@aranea
```
<!-- aranea-install:end -->

Start a new Claude Code session and run `/alpheus` to scan the working tree. The plugin can block a commit when it finds likely leftovers. It does not install a global command.

### Standalone CLI

For the interactive review, install the CLI separately. You can also use it without Claude Code.

**Upgrading an existing global Bun installation?** Run `bun remove -g alpheus` first. Installing a new Git tag over an older one can leave the old executable in place. Your repository backups stay in `.alpheus/backups/`.

<!-- x-release-please-start-version -->
```bash
bun install -g github:AraneaDev/alpheus#v1.0.0
```
<!-- x-release-please-end -->

For Claude Code, follow the [plugin update instructions](docs/install.md#update-the-plugin).

## Try a review

Run `alpheus demo` to explore a sample. In your own checkout, run `alpheus check` to see the file, line and reason for each finding. A finding can be intentional. Check the surrounding code before you remove it.

[Review changes and restore backups](docs/review.md) · [Finding types](docs/findings.md)

[License](LICENSE) · [Changelog](CHANGELOG.md)
