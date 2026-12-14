# Review findings and restore files

## The interactive review

`alpheus` on its own opens a split pane: the findings on the left, the surrounding source on the
right with the line to be removed marked where it sits.

- `↑`/`↓` or `j`/`k` move through the list.
- `<space>` toggles one finding, `a` toggles all of them.
- `<enter>` purges what is selected, after writing a backup.
- `q` or `<esc>` leaves without touching a file.

## Safety and rollback

![The output of alpheus clean: four items purged across three files, one scratch file deleted by name, and the path of the backup it can be restored from](./images/clean.svg)

Before a line is removed or a scratch file unlinked, every affected file is copied into
`.alpheus/backups/<timestamp>_<id>/`, beside a `manifest.json` that records each file's sha256 as
it was, what was about to happen to it, and its sha256 once the purge had finished.

That last hash is what lets a restore tell an untouched file from one you have worked on since. If
a file changed after the purge, `alpheus restore` refuses and names every file it would have
overwritten, and nothing on disk is altered. `--force` restores anyway.

```bash
alpheus restore          # back to the state before the most recent purge
alpheus restore <id>     # back to one particular snapshot
alpheus backups          # what there is to go back to
```

`.alpheus/` is appended to `.git/info/exclude` rather than to your `.gitignore`. The snapshots stay
out of `git status` and out of any commit, and the repository you share with other people does not
grow a line about a tool only you run.

Edits are applied bottom-up by line number, so removing one line never moves the line the next
finding points at.
