---
type: CommandRun
title: Failed sqlite3 query on macOS TCC.db access table schema
description: Attempted to inspect TCC permissions database schema
resource: agentmemory://observation/obs_mwzfanyp_fff21f70472c
tags: ["macOS TCC permissions database", "tccutil", "sqlite3 database schema inspection", "commandrun"]
timestamp: 2026-11-27T20:17:32.881125+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

An attempt to query the macOS TCC.db access table schema via sqlite3 failed with exit code 1 and produced no output. The command was part of a broader effort to grant microphone and speech recognition permissions, noting that tccutil only supports resets and direct sqlite manipulation may be SIP-protected.

## Facts
- Command ran sqlite3 on /Users/davec/Library/Application Support/com.apple.TCC/TCC.db to view .schema access
- Command failed with exit code 1 and produced no output
- Task ID: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
- Tool call ID: toolu_vrtx_018VjhYSsHfUFb2VSaeY67W7
- Duration: 452 ms

## Concepts
- macOS TCC permissions database
- tccutil
- sqlite3 database schema inspection

## Files
- `/Users/davec/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 5 · Confidence: 1_
