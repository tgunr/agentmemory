---
type: CommandRun
title: List Hermes sessions excluding cron entries
description: Executed filtered hermes sessions list command via terminal
resource: agentmemory://observation/obs_mtg1kf7o_ed33b9bd62ff
tags: ["Hermes CLI session management", "terminal command output filtering", "commandrun"]
timestamp: 2026-08-30T16:46:29.120612+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to list Hermes sessions while filtering out cron_ entries and limiting output to 20 lines. The command succeeded and returned exactly one active session titled "Fix duplicate agentmemory" in the Volumes workspace, last active 13 hours ago with ID 20260829_222045_99a6be. This suggests a recent agent memory debugging or development session.

## Facts
- Command: hermes sessions list 2>&1 | grep -v 'cron_' | head -20
- Exit code: 0, error: null
- One session returned: Title "Fix duplicate agentmemory", Workspace "Volumes", Last Active "13h ago", ID "20260829_222045_99a6be"

## Concepts
- Hermes CLI session management
- terminal command output filtering

_Importance: 3 · Confidence: 1_
