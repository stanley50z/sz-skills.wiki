---
type: workflow
title: Vendor update workflow
description: How update.py maps vendor skills to GitHub sources, synchronizes content, handles failures, and preserves customized skills.
tags: [updates, vendors, github]
---

# Vendor update workflow

Run updates from the checkout only after synchronizing repository history. The documented operator sequence is:

```sh
git pull --ff-only
python update.py
python setup.py
git diff
```

Commit only after reviewing the generated vendor diff. `update.py` requires Python and an authenticated `gh` CLI for GitHub Contents API calls.

## Synchronization model

`UPSTREAM` maps each local vendor directory to one or more `{repo, path, only}` sources. The updater lists each source through `gh api repos/<repo>/contents/<path>`, recursively descends directories, decodes base64 content, and writes text files into `skills/<name>`. Binary extensions including images and fonts are skipped; symlink entries are skipped. `browser-harness` is restricted to `SKILL.md`, while other mappings can synchronize directories.

```mermaid
sequenceDiagram
  participant Operator
  participant Updater
  participant GitHub
  participant Checkout
  Operator->>Updater: python update.py
  Updater->>GitHub: list contents and fetch files
  GitHub-->>Updater: JSON and base64 content
  Updater->>Checkout: write non-binary vendor files
  Updater-->>Operator: progress and warnings
  Operator->>Checkout: review diff then run setup.py
```

The sequence shows that update writes the checkout; installation is a separate explicit step.

## Preservation and failure semantics

- Names in `PATCHED` are logged as skipped and are not overwritten, even though they remain in `UPSTREAM` for provenance.
- `main()` skips every name in `PATCHED`; restored upstream skills that remain in `UPSTREAM` but are not in `PATCHED` are eligible. A failed `gh` listing or malformed JSON returns no data, logs a warning, and continues with other skills/sources; this can produce a partial update.
- `sync_remote_dir()` warns when a recursive listing fails; `decode_content()` makes an individual Contents request when a listing lacks inline content, and warns when content remains unavailable. Existing local files absent from the upstream listing are not removed, and the updater has no rollback transaction. Review `git diff` and status to detect stale or partial content.
- The updater does not run `git pull`, `setup.py`, tests, or commits for you.
- `setup.py` must follow an update so copied Codex targets and mirrors receive the reviewed checkout.

## Safe extension surface

To add a vendor source, update `UPSTREAM`, add the README catalog entry, and create the local `SKILL.md` through the normal source workflow. To protect local edits, use the customized-vendor procedure in [skill classification](skill-classification), not an untracked fork. There is no dedicated updater test suite; these failure and filtering claims are source-derived, while installation and skill-content coverage are tested as described in [validation and tests](validation-and-tests).