# Install the CLI

> [!WARNING]
> **Retired on 2026-12-24.** Alpheus is no longer maintained. It can flag working code, such as
> normal CLI output and paths in test fixtures, and it selects those findings for removal by
> default. If you still use it, check every selected finding before you purge.

## Requirements

[Bun](https://bun.sh/) 1.1 or newer and git 2.25 or newer, and nothing else. Alpheus makes no
network request of any kind, has no API key and sends no telemetry.

## Remove the plugin

The plugin is no longer listed in the Aranea marketplace. If you installed it before, its hook can
still block a commit. Remove it with:

```sh
claude plugin uninstall alpheus@aranea
```

Start a new Claude Code session afterwards.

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
