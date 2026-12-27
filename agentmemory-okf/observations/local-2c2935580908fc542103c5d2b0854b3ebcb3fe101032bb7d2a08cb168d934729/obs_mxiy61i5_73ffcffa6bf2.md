---
type: CommandRun
title: Git rebase --continue hits merge conflicts
description: ~/.hermes/hermes-agent terminal command
resource: agentmemory://observation/obs_mxiy61i5_73ffcffa6bf2
tags: ["git rebase", "merge conflict", "version control", "commandrun"]
timestamp: 2026-12-11T12:13:27.197895+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to continue an interrupted git rebase after restoring config_defaults.py from main. The rebase could not apply commit 97b7187a78 due to content conflicts in gateway/session_controls.py and locales/_keys.desktop.json, leaving both files in UU (unmerged) state. Other files auto-merged cleanly, and the rebase is now paused waiting for manual resolution.

## Facts
- Command checked out hermes_cli/config_defaults.py from main, staged it, and attempted git rebase --continue
- Rebase failed applying commit 97b7187a78 (chore: land stashed lint and desktop i18n index fixes)
- Content merge conflicts in gateway/session_controls.py and locales/_keys.desktop.json
- Auto-merged: hermes_cli/kanban_db_dispatch.py and tests/tui_gateway/test_projects_rpc.py
- Both conflicted files show UU status in git status --short
- Command exit code 0; rebase paused awaiting manual conflict resolution

## Concepts
- git rebase
- merge conflict
- version control

## Files
- `~/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `~/.hermes/hermes-agent/gateway/session_controls.py`
- `~/.hermes/hermes-agent/locales/_keys.desktop.json`
- `~/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`
- `~/.hermes/hermes-agent/tests/tui_gateway/test_projects_rpc.py`

_Importance: 5 · Confidence: 1_
