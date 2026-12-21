---
type: file_edit
title: Updated protected-app list in macOS memory optimization skill
description: Edited SKILL.md step 2 to add iTerm2 to the apps that must not be quit
resource: agentmemory://observation/obs_mta5hczs_7a3c34d965ba
tags: ["macOS memory optimization", "app termination / graceful quit", "osascript and System Events", "protected processes / avoid killing backend", "kill escalation with PID lookup", "file_edit"]
timestamp: 2026-08-26T13:49:27.685325+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

A skill document for macOS memory optimization was updated so its app-quitting routine protects three apps instead of two. The addition of iTerm2 prevents the agent from killing the terminal it is operating through, avoiding a disconnect or loss of control. The rest of the quit-and-escalate procedure was left intact.

## Facts
- Patch applied successfully to /Users/davec/.hermes/skills/macos/macos-memory-optimization/SKILL.md
- Step 2 now requires protecting Hermes, Finder, and iTerm2 from graceful quit
- iTerm2 added because it is the terminal/backend being driven, not just Hermes
- Prior text listed only Hermes and Finder as protected (backend only)
- Unchanged guidance remains: quit via `tell application "X" to quit`, poll `application "X" is running`, escalate to kill by PID after ~8s, then `kill -9` as last resort
- Linter skipped because no linter applies to .md files

## Concepts
- macOS memory optimization
- app termination / graceful quit
- osascript and System Events
- protected processes / avoid killing backend
- kill escalation with PID lookup

## Files
- `/Users/davec/.hermes/skills/macos/macos-memory-optimization/SKILL.md`

_Importance: 5 · Confidence: 1_
