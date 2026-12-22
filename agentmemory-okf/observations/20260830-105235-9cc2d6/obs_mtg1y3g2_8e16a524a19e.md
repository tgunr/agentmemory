---
type: CommandRun
title: hermes sessions list shows 5 recent chat sessions
description: Terminal command listing active and cron hermes sessions
resource: agentmemory://observation/obs_mtg1y3g2_8e16a524a19e
tags: ["hermes CLI", "session management", "cron sessions", "commandrun"]
timestamp: 2026-08-30T16:57:07.053419+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

The agent executed `hermes sessions list --limit 5` via terminal to inspect recent chat sessions. The command returned five sessions—three active sessions under workspace "davec" and two automated cron sessions for "Important-mail monitor · A". All sessions completed successfully with exit code 0, providing an inventory of current hermes session state.

## Facts
- Command: hermes sessions list --limit 5 2>&1 | head -20
- Exit code: 0, no error
- Three sessions belong to workspace "davec": "Compare Obsidian vs Notion" (just now), "How is basic-memory functi" (23m ago), "Accept chat session" (just now)
- Two cron sessions for "Important-mail monitor · A" with no workspace, IDs cron_4146a8cc1cca_20260830_103015 and cron_4146a8cc1cca_20260830_070017
- Session IDs use format YYYYMMDD_HHMMSS_hash

## Concepts
- hermes CLI
- session management
- cron sessions

_Importance: 3 · Confidence: 1_
