---
type: reference
title: sz-skills Wiki
description: Source-grounded map of skill ownership, installation, vendor updates, shared instructions, hooks, and validation in sz-skills.
---

# sz-skills Wiki

This repository is a personal collection of coding-agent skills. Its authoritative runtime is the Python setup and update tooling plus the checked-in `skills/`, `global/`, `hooks/`, and `githooks/` trees—not the generated wiki.

## Navigate by intent

- [Quickstart](quickstart) — install or selectively install skills, update vendors safely, and verify changes.
- [Skill catalog](skill-catalog) — current personal, vendor, and customized-vendor inventory with ownership and provenance.
- [Skill classification](skill-classification) — rules for adding and reclassifying skills without breaking synchronization.
- [Discovery and installation](discovery-and-installation) — how `setup.py` finds skills and populates each harness target.
- [Vendor update workflow](vendor-update-workflow) — how `update.py` pulls upstream content and preserves customized skills.
- [Global instructions](global-instructions) — how shared `AGENTS.md` and `CLAUDE.md` guidance reaches harnesses.
- [Hooks and repository sync](hooks-and-repository-sync) — plugin hooks, browser-session safety reminders, notifications, and Git hooks.
- [Validation and tests](validation-and-tests) — focused suites and the narrow checks to run after changes.

## System at a glance

```mermaid
flowchart TD
  Source["skills/ plus global/ hooks/ and githooks/"] --> Setup["setup.py"]
  Setup --> Harnesses["Claude Code, Codex, Opencode, and Pi targets"]
  Upstream["GitHub vendor repositories"] --> Update["update.py"]
  Update --> Source
  Source --> Tests["tests/"]
```

This diagram shows the two source-maintenance paths: installation from the checkout and vendor synchronization back into it.

## Scope boundary

The wiki documents the current checkout. It does not install hooks, run the setup/update workflow, publish to GitHub, or replace source documentation. Source links in each page point to the repository's `main` branch for navigation and review.
