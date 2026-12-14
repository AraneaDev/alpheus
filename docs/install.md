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

Hooks bind when a session starts, so start a new session after installing.

### The CLI on its own

Alpheus is not on npm. The CLI installs from this repository, with or without Claude Code:

```bash
bun install -g github:AraneaDev/alpheus
```

Every released version is listed on the
[releases page](https://github.com/AraneaDev/alpheus/releases).
