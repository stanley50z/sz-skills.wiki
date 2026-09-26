---
type: guide
title: Quickstart
description: Practical setup, update, verification, and safe maintenance guide for the sz-skills checkout.
tags: [quickstart, setup, maintenance]
---

# Quickstart

This wiki explains the current `sz-skills` checkout. Start with [Home](Home), then route work through the [skill catalog](skill-catalog) and [skill classification](skill-classification).

## Install everything

Requirements are Python 3.8+ and an authenticated `gh` CLI when resolving identity or updating vendors.

```sh
python setup.py
```

This discovers every `skills/*/SKILL.md`, removes repo-managed retired names, installs harness targets, renders global instructions, syncs plugin hook files, enables local Codex/Claude plugin registration, and registers `githooks/`. For a selected set, use `python interactive_setup.py`; enter indexes, ranges, or `all`.

Use `--github-username NAME`, `SZ_GITHUB_USERNAME`, or authenticated `gh` to personalize installed `AGENTS.md`. See [discovery and installation](discovery-and-installation) and [global instructions](global-instructions).

## Update vendor skills safely

```sh
git pull --ff-only
python update.py
python setup.py
git diff
```

Review partial failures and stale files before committing. `PATCHED` skills are intentionally skipped; see [vendor update workflow](vendor-update-workflow).

## Task routing

| Intent | Canonical page | Source entrypoints | Focused check |
|---|---|---|---|
| Add or classify a skill | [Skill classification](skill-classification) | `README.md`, `update.py` `UPSTREAM`/`PATCHED`, `skills/<name>/SKILL.md` | `python -m unittest tests.test_mattpocock_skills` when applicable |
| Change installation or links | [Discovery and installation](discovery-and-installation) | `setup.py` `discover_skills`, `install_skills`, `remove_retired_skills` | `python -m unittest tests.test_setup_skill_installation` |
| Refresh upstream content | [Vendor update workflow](vendor-update-workflow) | `update.py` `UPSTREAM`, `main`, `sync_remote_dir` | Review `git diff`; no dedicated updater suite |
| Change shared agent guidance | [Global instructions](global-instructions) | `global/AGENTS.md`, `global/CLAUDE.md`, `setup.py` `install_global_instructions` | `python -m unittest tests.test_setup_global_instructions` |
| Change plugin or browser hooks | [Hooks and repository sync](hooks-and-repository-sync) | `hooks/`, `setup.py` plugin sync, `githooks/` | `python -m unittest tests.test_setup_plugin_hooks tests.test_setup_git_hooks` |
| Change interactive setup | [Discovery and installation](discovery-and-installation) | `interactive_setup.py` `parse_selection` | `python -m unittest tests.test_interactive_setup` |

## Preservation rules

Do not edit installed copies as a durable customization. Keep local vendor edits in the checkout, retain upstream provenance, and add the skill to `PATCHED`; setup copies/links are managed outputs. Do not install automatic infrastructure beyond the explicit repository setup and existing hooks. Keep source changes reviewed and uncommitted until intentionally committed.

## Backlog

None identified for the requested scope. Runtime hook behavior is documented from source and focused registration tests; a full external-harness end-to-end test is not present in this checkout.
