---
type: architecture
title: Discovery and installation
description: How setup.py discovers skills, removes retired entries, and installs links or copies into supported coding harnesses.
tags: [installation, discovery, harnesses]
---

# Discovery and installation

[`setup.py`](https://github.com/stanley50z/sz-skills/blob/main/setup.py) treats each immediate child directory of `skills/` that contains `SKILL.md` as installable. `discover_skills()` sorts those names; it does not consult README classification or `UPSTREAM`. `main()` exits with status 1 and `No skills found.` when no qualifying directory exists, so a new skill must have its manifest before setup can install anything.

A removal or reclassification is a coordinated change: remove the local directory and README entry when retiring a skill; retain/update `UPSTREAM` only when provenance remains meaningful; add the name to `RETIRED_SKILLS` if old managed targets must be purged; and update the catalog tests. `UPSTREAM` and `PATCHED` govern vendor refresh, not discovery. `tests/test_mattpocock_skills.py` catches missing local/mapping/patched expectations, while `tests/test_design_skill_migration.py` catches migration and retired-name drift.

## Target topology

| Target | Current behavior | Reason |
|---|---|---|
| `~/.claude/skills` | Link to repository skill; Windows uses an NTFS junction, Unix uses a symlink | Claude sees live checkout content |
| `~/.config/opencode/skills` | Same link behavior | Opencode sees live checkout content |
| `~/.codex/skills` | Real copied directories, ignoring `__pycache__` and `*.pyc` | Avoids Codex names such as `sz-skills:<skill>` from resolved links |
| `~/.agents/skills` | Link/junction to the copied Codex directory | Codex-compatible scanners see one canonical plain-name copy |

The source of truth remains `skills/<name>/`. A setup rerun replaces managed targets, so local edits made directly in installed copies are not a preservation mechanism. `remove_retired_skills()` deletes only the explicit `RETIRED_SKILLS` list and leaves unrelated skills alone. On Windows, junction creation needs no administrator/developer mode; file instruction links fall back to hard links if needed.

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: an unescaped angle bracket inside a label breaks rendering; rephrase the label. -->
```text
flowchart LR
  Repo["skills/<name>"] --> Claude["Claude and Opencode links"]
  Repo --> Codex["Codex copied root"]
  Codex --> Agents[".agents mirror links"]
```

This topology shows why edits in the checkout propagate to linked targets but require setup to refresh copied Codex content.

## Full setup lifecycle

`main()` discovers skills, removes retired names, installs all skills, resolves a GitHub username, installs global instructions, synchronizes Codex hook files, enables Codex and Claude plugin configuration, and points Git at `githooks/`. It reports individual failures rather than silently changing the source tree.

`interactive_setup.py` reuses the same installers after parsing `all`, comma-separated indexes, and inclusive ranges such as `2-5`; duplicate selections collapse and invalid or missing selections fail before installation.

## Focused evidence

`tests/test_setup_skill_installation.py` proves copied Codex content, `.agents` mirroring, Claude link behavior, stale retired removal, and preservation of unrelated installed skills. Interactive parsing and plugin/global setup are covered by their named suites in [validation and tests](validation-and-tests).