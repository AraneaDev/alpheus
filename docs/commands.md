# Commands and Claude Code hooks

## Commands

![The output of alpheus check: five findings grouped by class, each naming the file and line, quoting the source line and the reason it was flagged](./images/check.svg)

```text
alpheus                      Interactive review and purge
alpheus check [flags]        Non-interactive scan; exits 1 on anything confident enough to act on
alpheus clean [flags]        Purge what it is confident about, with a backup
alpheus restore [id]         Restore the working tree from a snapshot (default: the latest)
alpheus backups              List the snapshots there are
alpheus demo                 The interactive review, with made-up findings
alpheus help                 Usage and flags
```

`--json` prints machine-readable output and works for every command. `--quiet` belongs to `check`
and drops the table, leaving only the exit code. `--dry-run` belongs to `clean` and reports what
would have gone without removing it. `--min-confidence <0..1>` moves the bar described below, and
`--force` belongs to `restore`.

## In Claude Code

`/alpheus` runs the scan and hands the findings to the agent to present.

A `PreToolUse` hook watches Bash calls for a `git commit` and, when the working tree still holds
findings it is confident about, names the first five of them and blocks the commit. The findings
reach the model, so the agent can clean up after itself rather than committing over the top.

Findings below the confidence bar never block. Set `ALPHEUS_HOOK_MODE=warn` to have the hook report
without stopping the commit, or `ALPHEUS_HOOK_MODE=off` to disable it.
