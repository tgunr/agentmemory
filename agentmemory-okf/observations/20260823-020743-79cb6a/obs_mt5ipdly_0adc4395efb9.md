---
type: CommandRun
title: Killed desktop-core process group and verified shutdown
description: Sent SIGTERM to pgid 22207, confirmed all hermes/ui-tui/mcp processes stopped
resource: agentmemory://observation/obs_mt5ipdly_0adc4395efb9
tags: ["process group termination", "SIGTERM", "pgrep process verification", "desktop-core shutdown", "commandrun"]
timestamp: 2026-08-23T08:00:45.858454+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 4
confidence: 1
---
# Summary

Sent TERM to the desktop-core process group (pgid 22207) to shut it down. After waiting 3 seconds, process 22207 was confirmed terminated, and a check for any lingering hermes core, ui-tui, or mcp watchdog processes returned empty, indicating a clean shutdown of the desktop environment.

## Facts
- Sent SIGTERM to process group 22207 (desktop-core)
- Process 22207 verified terminated after 3-second grace period
- No remaining processes matching hermes-agent/tools/mcp_stdio_watchdog, ui-tui/dist/entry.js, or bin/hermes
- Command exit code 0; all child processes stopped

## Concepts
- process group termination
- SIGTERM
- pgrep process verification
- desktop-core shutdown

_Importance: 4 · Confidence: 1_
