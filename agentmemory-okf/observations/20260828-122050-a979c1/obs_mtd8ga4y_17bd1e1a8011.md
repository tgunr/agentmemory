---
type: file_edit
title: Added `use` command documentation to projects SKILL.md
description: Documented session-project linking command in command table
resource: agentmemory://observation/obs_mtd8ga4y_17bd1e1a8011
tags: ["session-project linking", "state.db cwd update", "Desktop sidebar nesting", "HERMES_SESSION_ID", "file_edit"]
timestamp: 2026-08-28T17:35:54.704667+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 4
confidence: 1
---
# Summary

A new `use` command was documented in the projects skill command table. It sets which project the current session is "in" for session history by both linking the session to the project and pointing its cwd in state.db at the project path, enabling nesting in the Desktop sidebar.

## Facts
- Edited /Users/davec/.hermes/profiles/cc/skills/productivity/projects/SKILL.md
- Added new row for `use <name> [--session ID] [--note TEXT]` command in the command table
- The command links the current session to a project and updates its cwd in state.db so it nests in the Desktop sidebar
- Session id auto-reads $HERMES_SESSION_ID or can be passed via --session; de-dup safe

## Concepts
- session-project linking
- state.db cwd update
- Desktop sidebar nesting
- HERMES_SESSION_ID

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/SKILL.md`

_Importance: 4 · Confidence: 1_
