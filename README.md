<div align="center">

# Alpheus

<img src="docs/media/mark.svg" width="56" alt="">

**Catch debug leftovers before you commit.**

[Install](#install) · [Documentation](https://araneadev.github.io/alpheus/) · [Tool page](https://aranea.dev/tools/alpheus)

[![Release](https://img.shields.io/github/v/release/AraneaDev/alpheus?label=release&include_prereleases)](https://github.com/AraneaDev/alpheus/releases)
[![Tests](https://img.shields.io/badge/tests-102%20passing-2b8a3e)](test/)

</div>

Alpheus checks a Git working tree for debug prints, scratch files and other leftovers. Review a proposed removal beside the code it would change.

![A list of findings beside a proposed deletion](docs/images/tui.svg)

## Install

Pre-release. Requires Bun 1.1+ and Git 2.25+.

<!-- aranea-install:start -->
Install from the Aranea marketplace:

```sh
claude plugin marketplace add https://github.com/AraneaDev/aranea-marketplace
claude plugin install alpheus@aranea
```
<!-- aranea-install:end -->

For the standalone CLI, install the tagged release.

<!-- x-release-please-start-version -->
```bash
bun install -g github:AraneaDev/alpheus#v0.2.1
```
<!-- x-release-please-end -->

## Try a review

Run `alpheus demo` to explore a sample. In your own checkout, run `alpheus check` to see the file, line and reason for each finding. A finding can be intentional. Check the surrounding code before you remove it.

[Review changes and restore backups](docs/review.md) · [Finding types](docs/findings.md)

[License](LICENSE) · [Changelog](CHANGELOG.md)
