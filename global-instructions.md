---
type: architecture
title: Global instructions
description: How repository-managed AGENTS.md and CLAUDE.md guidance is installed, personalized, and consumed by supported harnesses.
tags: [instructions, configuration, harnesses]
---

# Global instructions

`global/AGENTS.md` is the shared instruction source for Codex, Pi, and Opencode. `global/CLAUDE.md` is a short Claude-specific bridge that imports the Agents file. `setup.py` installs these at user scope:

- `global/AGENTS.md` → `~/.codex/AGENTS.md`
- `global/AGENTS.md` → `~/.pi/agent/AGENTS.md`
- `global/AGENTS.md` → `~/.config/opencode/AGENTS.md`
- `global/CLAUDE.md` → `~/.claude/CLAUDE.md`

For `AGENTS.md`, setup writes a generated copy, optionally prepending a `User Identity` section. Resolution precedence is explicit `--github-username`, then `SZ_GITHUB_USERNAME`, then authenticated `gh api user --jq .login`; if unavailable, it installs generic instructions and warns. `CLAUDE.md` is linked rather than identity-rendered.

The shared guidance establishes engineering preferences, testing, browser ownership/cleanup, repository-question handling, Windows shell conventions, and scope rules. It is policy context, not skill classification or an updater registry. See [`global/AGENTS.md`](https://github.com/stanley50z/sz-skills/blob/main/global/AGENTS.md) and [`global/CLAUDE.md`](https://github.com/stanley50z/sz-skills/blob/main/global/CLAUDE.md).

## Lifecycle invariant

Installed Agents files are snapshots: changing the source later does not change an existing generated target until `python setup.py` runs again. Setup creates missing parent directories; a missing source causes that individual installation to report a failure and continue, while an existing managed target is replaced. `CLAUDE.md` is linked rather than identity-rendered. Tests prove identity precedence, authenticated-CLI lookup, generic fallback, exact target set, identity rendering, and explicit CLI forwarding in `tests/test_setup_global_instructions.py`.
