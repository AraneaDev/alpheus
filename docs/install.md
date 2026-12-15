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

If you already installed the CLI globally with Bun, remove the old package first.
Bun 1.4.0 can report the new Git tag while still running the previous version.
Your backups stay in `.alpheus/backups/` in each repository.

```sh
bun remove -g alpheus
```

For a new installation or after removal, install the tagged release below.
Run `alpheus demo` to try the interactive review on sample data.

<!-- x-release-please-start-version -->

```bash
bun install -g github:AraneaDev/alpheus#v1.0.0
```
<!-- x-release-please-end -->

Every released version is listed on the
[releases page](https://github.com/AraneaDev/alpheus/releases).
