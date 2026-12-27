---
type: CommandRun
title: Inspected /projects command implementation across CLI, gateway, and desktop
description: Terminal command showing merge conflict in session_commands.py and commit 139be47311 details
resource: agentmemory://observation/obs_mxix859a_7792ec424d1b
tags: ["/projects slash command", "merge conflict resolution", "CLI/TUI/desktop command parity", "プロジェクトコマンド", "commandrun"]
timestamp: 2026-12-11T11:47:05.758826+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A terminal inspection revealed an unresolved merge conflict in gateway/session_commands.py regarding the _HANDLER_CONTROLS frozenset, where commit 139be47311 adds 'projects' (along with subgoal/heartbeat) that HEAD does not have. The same commit registers /projects in hermes_cli/commands.py as a Session command with alias 'proj', and implements project switching logic in hermes_cli/projects_switch.py for TUI, CLI, and desktop parity.

## Facts
- Terminal command ran successfully (164ms, status ok) inspecting gateway/session_commands.py, hermes_cli/commands.py, and git show of commit 139be47311
- Commit 139be47311 "feat(projects): /projects lists and switches Projects on TUI, CLI and Desktop" adds /projects as first-class slash command
- Merge conflict in gateway/session_commands.py _HANDLER_CONTROLS: HEAD lacks 'projects' and 'subgoal'/'heartbeat'; incoming branch adds them
- hermes_cli/commands.py line 118: CommandDef("projects", "List Project workspaces, or move this session into one", "Session", aliases=("proj",), args_hint="[name|slug]")
- hermes_cli/projects_switch.py holds resolution/list rules: primary folder precedence, exact-then-case-insensitive match, ← here marker
- TUI, classic CLI, and gateway agree on which folder a project opens per commit 139be47311

## Concepts
- /projects slash command
- merge conflict resolution
- CLI/TUI/desktop command parity
- プロジェクトコマンド

## Files
- `gateway/session_commands.py`
- `hermes_cli/commands.py`
- `hermes_cli/projects_switch.py`
- `apps/desktop/src/lib/desktop-slash-registry.json`

_Importance: 5 · Confidence: 1_
