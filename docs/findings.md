# Findings and confidence

## What it finds

| Class | What it catches |
| :--- | :--- |
| `[LOG]` | Debug output added to watch execution: `console.log/debug/dir/time`, Python `print`, `breakpoint`, `pdb.set_trace`, `logging.debug`, Rust `dbg!` and `println!`, Go `fmt.Print*` and `log.Print*`, PHP `var_dump`, `print_r`, `dd`, shell `set -x` and `echo "DEBUG:..."` |
| `[SUPPRESS]` | A checker told to be quiet: `@ts-ignore`, `@ts-expect-error`, `@ts-nocheck`, `eslint-disable`, `biome-ignore`, `prettier-ignore`, `# noqa`, `# type: ignore`, `#[allow(...)]`, `//nolint`, `@phpstan-ignore`, `@psalm-suppress` |
| `[TOMBSTONE]` | Three or more consecutive commented-out lines that still read as code |
| `[PATH]` | A hardcoded home directory: `/home/<user>/`, `/Users/<user>/`, `C:\Users\<user>\` |
| `[SCRATCH]` | An untracked leftover: `*.tmp`, `*.scratch` and `*.bak` anywhere, plus `temp.*`, `scratch.*`, `dump.json`, `debug.log` and throwaway scripts like `t.py` at the repository root or under `scratch/` and `tmp/` |

Seven languages are recognised by extension: TypeScript, JavaScript, Python, Rust, Go, PHP and
shell. A file in anything else is still read for workstation paths and dead code, because neither
of those needs to know what language it is looking at.

What gets read is the additions in the staged and the unstaged diff, plus untracked files. Code
that was already in the file is left alone, so a `console.log` that has sat in the repository for a
year is not a finding.

Detection is deterministic: patterns per language, comment classification, and a language map keyed
on the file extension. No model, no tokens, no network request, and the same working tree answers
the same way twice.

## How sure it has to be

Every finding carries a confidence. `clean` and the interactive review act at 0.8 and above, and
report everything below that as needing your eye instead of removing it. A `console.log` left in a
fix scores 0.95. A `@ts-expect-error` scores 0.4, because unlike `@ts-ignore` it fails the build
when it is no longer needed, so it is usually load-bearing. A `/home/runner/` path inside a CI
workflow scores 0.3, because that is how the build works rather than a path to one machine.

`--min-confidence 0` acts on everything, which is what `alpheus check` used to do before it learned
to tell these apart.

With no TTY, plain `alpheus` prints the same table `check` does and exits the same way, which is
what makes it usable from a script or a git hook.

## What Alpheus does not do

It does not judge. `println!` in Rust is how a program writes its output as well as how somebody
traces a fault, and Alpheus flags both. So does a `print` in a Python script whose whole job is to
print. That is what the review pane is for: the tool finds candidates, and which of them are debris
is yours to say.

It reads additions and untracked files, and nothing else. Code that was already in the file is
never a finding and is never modified.

It never commits and never stages. It cleans a working tree and stops there.

It calls no model, spends no tokens, makes no network request and sends nothing anywhere.
