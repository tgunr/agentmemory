---
type: CommandRun
title: Git branch state comparison between main and tg/main
description: Ran in ~/.hermes/hermes-agent to check rebase state, commit divergence, and diff stats
resource: agentmemory://observation/obs_mt5h2x1u_e9f961888a7a
tags: ["git branch comparison", "git rev-list left-right count", "git diff stat", "commandrun"]
timestamp: 2026-08-23T07:15:18.351558+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 4
confidence: 1
---
# Summary

Inspected the local Hermes agent git repository to determine branch divergence between main and tg/main. No rebase or merge is in progress. main is 68 commits ahead of tg/main while tg/main has 1 unique commit. The diff shows heavy deletion of test files (~9875 deletions) with comparatively few insertions, plus targeted edits to skills guard, gateway methods, and documentation.

## Facts
- Working directory: ~/.hermes/hermes-agent
- No rebase-merge or rebase-apply in progress
- git rev-list --left-right --count main...tg/main returned 68 commits ahead on main, 1 ahead on tg/main
- main tip: 1684877868, 2026-08-22 23:46:06 -0700, fix(update): gateway killed by restart phase fails fleet check
- tg/main tip: 8630981230, 2026-08-22 10:25:00 -0500, fix(quick_commands): substitute $1/$@ args in slash command dispatch
- git diff --stat main tg/main: 145 files changed, 1272 insertions, 9875 deletions
- Many test files deleted (e.g., test_nous_subscription.py, test_shim_fail_closed_windows_live.py, test_update_shim_fail_closed.py)
- Some source/doc changes in tools/skills_guard.py, tui_gateway/methods_tools.py, and website docs
- Exit code: 0, no error

## Concepts
- git branch comparison
- git rev-list left-right count
- git diff stat

## Files
- `~/.hermes/hermes-agent`
- `tests/hermes_cli/test_nous_subscription.py`
- `tools/skills_guard.py`
- `tui_gateway/methods_tools.py`
- `website/docs/getting-started/updating.md`

_Importance: 4 · Confidence: 1_
