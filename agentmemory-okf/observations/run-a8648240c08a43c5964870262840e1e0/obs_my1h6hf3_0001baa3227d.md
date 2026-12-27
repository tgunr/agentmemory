---
type: CommandRun
title: Time Machine permission errors on mini.local
description: SSH log query shows SystemUIServer denied access to multiple /Volumes mounts
resource: agentmemory://observation/obs_my1h6hf3_0001baa3227d
tags: ["macOS Time Machine permissions", "TCC (Transparency Consent and Control)", "SystemUIServer Operation not permitted", "macOS log show command", "Full Disk Access", "commandrun"]
timestamp: 2026-12-24T11:25:31.695064+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

An SSH command to mini.local queried system logs for Time Machine, sandbox, TCC, and permission denial events. The output shows SystemUIServer being denied access to read capabilities for eleven different /Volumes mounts, all returning "Operation not permitted" errors under the TimeMachine General domain. This indicates a TCC or Full Disk Access issue affecting Time Machine's ability to enumerate external volumes.

## Facts
- Command executed via SSH on mini.local targeting logs from 2026-12-24 05:11:55 to 05:12:00
- SystemUIServer[960] repeatedly failed to read capabilities for /Volumes/ai, /Volumes/davec, /Volumes/alpha, /Volumes/beta, /Volumes/3cl, /Volumes/www, /Volumes/mcp, /Volumes/zips, /Volumes/design, /Volumes/projects, /Volumes/private
- All errors report "Operation not permitted" under [com.apple.TimeMachine:General]
- Command completed successfully with status ok and no error message
- Duration was 2925 ms

## Concepts
- macOS Time Machine permissions
- TCC (Transparency Consent and Control)
- SystemUIServer Operation not permitted
- macOS log show command
- Full Disk Access

## Files
- `/Volumes/ai`
- `/Volumes/davec`
- `/Volumes/alpha`
- `/Volumes/beta`
- `/Volumes/3cl`
- `/Volumes/www`
- `/Volumes/mcp`
- `/Volumes/zips`
- `/Volumes/design`
- `/Volumes/projects`
- `/Volumes/private`

_Importance: 5 · Confidence: 1_
