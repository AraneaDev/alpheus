---
layout: home
title: Alpheus documentation
titleTemplate: false
hero:
  name: Alpheus
  text: "Catch debug leftovers before you commit"
  tagline: "Review stray logs, scratch files and disabled checks in context. Alpheus backs up the files you choose to clean."
  actions:
    - theme: brand
      text: Install
      link: /install
    - theme: alt
      text: Try the demo
      link: /review
---

> [!WARNING]
> **Retired on 2026-12-24.** Alpheus is no longer maintained. It can flag working code, such as
> normal CLI output and paths in test fixtures, and it selects those findings for removal by
> default. If you still use it, check every selected finding before you purge.

<div class="kn-frame">
<img src="./images/tui.svg" width="798" height="420" alt="Alpheus lists findings on the left and marks the selected line in its source file on the right.">
</div>
<div class="kn-caption">The preview shows the line that would disappear and the code around it.</div>

## Try a cleanup on sample changes

After [installing the CLI](./install.md), open the demo.

```sh
alpheus demo
```

1. Move through the findings with the arrow keys. Compare a debug log with an intentional message.
2. Press **Space** to change the selection. Check the preview before removing anything.
3. Press **Q** to leave the files alone. In a real review, **Enter** applies the selected removals after making a backup.

## Recover a file

![Alpheus lists removed lines and the location of the backup](./images/clean.svg)

Use `alpheus backups` to find the snapshot and `alpheus restore` to undo the most recent cleanup. If a file changed since then, Alpheus stops and names the file. [Review the restore rules](./review.md#safety-and-rollback) before deciding what to keep.

## Choose a guide

- [Findings and confidence](./findings.md) explains why a line was flagged.
- [Commands and Claude Code hooks](./commands.md) shows how to check changes in your usual workflow.
- [All Alpheus guides](./README.md)
