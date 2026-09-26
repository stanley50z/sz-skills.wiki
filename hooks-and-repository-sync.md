---
type: architecture
title: Hooks and repository synchronization
description: Hook registration, runtime events, browser-session safety behavior, notifications, and Git-driven resynchronization.
tags: [hooks, plugins, operations]
---

# Hooks and repository synchronization

`setup.py` installs skills and also manages two kinds of automation: user-level Codex/Claude plugin hooks and repository Git hooks. Hook sources live under `hooks/`; do not edit the generated `.codex-hook-plugin` copy. Setup sequences hook-file synchronization, then plugin enablement, then Git-hook registration after skills and global instructions. Equal hook bytes are not rewritten and produce a zero-change synchronization count; stale managed files are removed.

## Plugin registration and events

Codex registers `hooks/hooks-codex.json` under the local `sz-skills@sz-skills` plugin. Claude receives the corresponding local plugin registration through its settings and installed-plugin state. Registration is idempotent: JSON is written only when changed, existing unrelated Claude settings/hooks remain, and existing installation timestamps are retained unless path or version changes. `sync_codex_hook_plugin_hooks()` copies every hook source except Claude-only `hooks.json` and `session-start`, removes stale target files, and leaves the package context-only without a `skills/` directory. `tests/test_setup_plugin_hooks.py` covers filtering, stale removal, no-op synchronization, registration, and preservation.

| Event | Matcher | Implementation | Boundary |
|---|---|---|---|
| Codex `SessionStart` | `startup|resume|clear` | `session-start-codex` | Synchronously injects Chrome DevTools MCP ownership guidance |
| Codex `PostToolUse` | `^mcp__chrome[_-]devtools__` | `mark-cdp-tool-use` | Records a marker for the active turn; timeout 10 seconds |
| Codex `Stop` | all | `stop-cdp-session-reminder` and `agent-notify Codex` | Reminder checks marker/transcript evidence and only reminds about owned isolated sessions; notification is detached; each timeout is 30 seconds |
| Claude session start | Claude-only `session-start` wiring | `session-start` | Not copied into the Codex package |
| Claude/Codex stop | plugin-specific registration | `agent-notify` | Desktop notification is Windows toast, macOS, or Linux and must not delay turn end |

The browser reminder does not run cleanup scripts and must not close sessions owned by another agent. Supporting files are `agent-notify.py`, `mark-cdp-tool-use.py`, `stop-cdp-session-reminder.py`, and the platform wrapper `run-hook.cmd`.

## Git hooks

`install_git_hooks()` sets `core.hooksPath` to `githooks/`. `post-commit` reruns setup when a commit touches `skills/` or `global/`; `post-merge` runs setup after merge-based pulls. This keeps installations synchronized after repository changes, but it is not a vendor updater and does not publish the wiki.

```mermaid
flowchart TD
  Change["Commit or merge changes"] --> GitHook["githooks post-commit or post-merge"]
  GitHook --> Setup["python setup.py"]
  Setup --> Installed["skill copies links globals and plugin hooks"]
```

This lifecycle is source-grounded in `githooks/` and `setup.py`; no hook should be installed outside the explicit setup workflow.

## Validation

`tests/test_setup_plugin_hooks.py` covers registration and stale synchronization; `tests/test_setup_git_hooks.py` covers `core.hooksPath`; hook runtime behavior is primarily established by source and README evidence rather than a complete end-to-end harness suite. See [validation and tests](validation-and-tests).