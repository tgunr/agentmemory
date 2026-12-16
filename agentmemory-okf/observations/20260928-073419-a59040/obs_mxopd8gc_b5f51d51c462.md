---
type: Error
title: Memory capacity exceeded
description: Failed to add new cron and mail configuration facts
resource: agentmemory://observation/obs_mxopd8gc_b5f51d51c462
tags: ["cron cwd gotcha", "himalaya mail client", "memory management", "OAuth connector troubleshooting", "error"]
timestamp: 2026-12-15T12:53:43.308339+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

An attempt to update the memory with specific technical nuances regarding Cron working directories and Himalaya mail configuration failed because the memory buffer is full (3,954/4,096 chars). The system requires a batched operation to patch/remove old entries and add these new ones simultaneously.

## Facts
- Cron `cwd` error: If `TERMINAL_CWD` is a relative ".", the gateway rejects cron runs with `invalid_params field=cwd`. Fix with `hermes cron edit <id> --workdir /Users/davec`.
- Mail: `himalaya` is located at `/opt/homebrew/bin/himalaya`.
- Mail accounts: default=iCloud (davec@mac.com), gmail=davec@carltontc.com.
- Mail troubleshooting: A mail-monitor run might claim `himalaya` is not configured if Gmail OAuth is disconnected; prioritize testing `himalaya` directly.

## Concepts
- cron cwd gotcha
- himalaya mail client
- memory management
- OAuth connector troubleshooting

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
