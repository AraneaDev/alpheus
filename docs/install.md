# Install the CLI or plugin

## Requirements

[Bun](https://bun.sh/) 1.1 or newer and git 2.25 or newer, and nothing else. Alpheus makes no
network request of any kind, has no API key and sends no telemetry.

## Install

Install from the Aranea marketplace:

```sh
claude plugin marketplace add https://github.com/AraneaDev/aranea-marketplace
claude plugin install alpheus@aranea
```

Start a new Claude Code session and run `/alpheus` to scan the working tree.
The plugin checks Bash calls to `git commit` and can block a commit when it
finds likely leftovers. Scanning works without the standalone CLI.

## Update the plugin

```sh
claude plugin marketplace update aranea
claude plugin update alpheus@aranea
```

Restart Claude Code to load the updated hooks.

## Install or update the standalone CLI

The interactive review runs in your terminal. Install the tagged release with
Bun, then run `alpheus demo` to try it on sample data.

<!-- x-release-please-start-version -->

```bash
bun install -g github:AraneaDev/alpheus#v1.0.0
```
<!-- x-release-please-end -->

Every released version is listed on the
[releases page](https://github.com/AraneaDev/alpheus/releases).
