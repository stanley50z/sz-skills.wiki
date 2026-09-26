---
type: reference
title: Validation and tests
description: Focused test suites and narrow commands for validating classification, setup, global instructions, hooks, migrations, and skill content.
tags: [testing, validation]
---

# Validation and tests

The repository uses Python `unittest` suites. Run the whole suite with `python -m unittest discover -s tests`, or prefer the narrowest file relevant to a change.

| Change | Focused suite | What it proves |
|---|---|---|
| Skill copy/link topology or retired names | `tests/test_setup_skill_installation.py` | Codex is copied, `.agents` mirrors the copy, Claude is linked/junctioned, retired names are removed, unrelated skills remain |
| Interactive selection | `tests/test_interactive_setup.py` | `all`, indexes, ranges, duplicates, invalid ranges, and missing skills |
| Global instruction destinations and identity | `tests/test_setup_global_instructions.py` | Target roots, explicit/environment/`gh` precedence, missing-CLI fallback, rendered identity, snapshots, and CLI forwarding |
| Plugin configuration and file sync | `tests/test_setup_plugin_hooks.py` | Codex/Claude registration, generated state, copied files, exclusions, and stale-file removal |
| Git integration | `tests/test_setup_git_hooks.py` | `core.hooksPath` setup and relevant repository conditions |
| Retired/migrated skills | `tests/test_design_skill_migration.py` | Visual-design migration and retired-name expectations |
| Local skill behavior | `tests/test_global_project_preferences_skill.py`, `tests/test_mattpocock_skills.py` | Focused contracts for selected skill content and customized/vendor suite behavior |

## Narrow validation recipes

- After changing discovery or installation: `python -m unittest tests.test_setup_skill_installation`
- After changing interactive selection: `python -m unittest tests.test_interactive_setup`
- After changing global targets or identity: `python -m unittest tests.test_setup_global_instructions`
- After changing plugin or Git integration: run the corresponding `test_setup_plugin_hooks` or `test_setup_git_hooks` module.
- After changing vendor metadata or local skill content: run the relevant skill-content tests, then `python update.py` only when an update is explicitly intended.

The updater has no dedicated test module in this checkout; its filtering, partial-failure, and stale-file semantics are source-inspection claims and must be checked by reviewing `update.py` and the resulting diff. Runtime hook behavior similarly has focused registration tests but no claim of complete external-harness coverage.
