---
type: reference
title: Skill catalog and ownership
description: Inventory of the repository's personal, vendor, and customized vendor skills, with the source of truth and lifecycle each uses.
tags: [skills, ownership, catalog]
---

# Skill catalog and ownership

`README.md` is the human-facing catalog; `update.py` is the machine-facing vendor map; `setup.py` discovers installable directories independently by checking for `SKILL.md`.

## Ownership classes

| Class | Current local examples | Source of truth | Update behavior |
|---|---|---|---|
| Personal | `download-online-video`, `global-project-preferences`, `repo-visualizer`, `commit`, `openwiki`, `setup-git-repo`, `t3code-file-links` | Local `skills/<name>/` and the `My Skills` table in `README.md` | Not in `UPSTREAM`; maintained locally |
| Original vendor | `frontend-design`, `browser-harness`, `unslop`, most non-patched Matt Pocock skills, `remotion-best-practices` | Local directory plus `UPSTREAM` entry and README source link | `python update.py` refreshes it |
| Customized vendor | `handoff`, `setup-matt-pocock-skills`, `to-spec`, `tdd`, `to-tickets`, `implement`, `prototype`, `wayfinder`, `grilling` | Local edits plus provenance in `UPSTREAM`, `PATCHED`, and README rationale | Update script deliberately skips it |

The complete vendor mapping is in [`update.py`](https://github.com/stanley50z/sz-skills/blob/main/update.py), while descriptions and upstream paths are cataloged in [`README.md`](https://github.com/stanley50z/sz-skills/blob/main/README.md). `setup.py:discover_skills()` discovers skills by scanning only the immediate children of `skills/` and retaining directories that contain `SKILL.md`; discovery is not itself a classification signal.

## Catalog dimensions

`setup.py:discover_skills()` includes only local directories containing `SKILL.md`; `update.py:UPSTREAM` identifies vendor-backed sources; `PATCHED` protects selected local customizations; and `RETIRED_SKILLS` removes old managed names from targets. Therefore an upstream mapping is not proof that a local skill is present or installable. `frontend-design` is an active vendor mapping; generator-supplied capabilities such as `mermaid-diagrams` and `write-connector` are outside this repository's skill catalog; and retired names such as `browser-use`, `ketch`, `writing-plans`, and `test-driven-development` are cleanup-only names, not current discovered skills. The migration and catalog tests in `tests/test_mattpocock_skills.py` and `tests/test_design_skill_migration.py` enforce representative presence, mapping, patched, and retirement claims.

## Maintainer invariants

- A local directory name must match the skill name in its `SKILL.md`; vendor names remain the official upstream names.
- Adding a personal skill means adding `skills/<name>/SKILL.md` and a README `My Skills` entry, but not `UPSTREAM` or `PATCHED`.
- Adding an original vendor skill requires its upstream mapping and README vendor entry, but not `PATCHED`.
- A customized vendor skill must already have existed as an original vendor skill. Keep its `UPSTREAM` provenance, add it to `PATCHED`, and move its README entry to `Vendor Skills (customized)`.

Retired names are a separate installation concern: `setup.py` removes explicit stale names such as former visual-design, Superpowers, and renamed skills from managed targets; they are not current catalog entries.

## Evidence and navigation

Read [skill classification](skill-classification) before changing ownership, [discovery and installation](discovery-and-installation) before changing install behavior, and [vendor update workflow](vendor-update-workflow) before changing provenance or customization handling.
