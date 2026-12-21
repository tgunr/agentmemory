---
type: CommandRun
title: Memory DB backup and watchdog parent termination
description: Stopped 3 mcp_stdio_watchdog parents owning basic-memory mcp children
resource: agentmemory://observation/obs_mtg2sn8g_4dfbee52ffe4
tags: ["process termination", "mcp_stdio_watchdog", "memory database backup", "commandrun"]
timestamp: 2026-08-30T17:20:52.379222+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

Created a fresh 57MB backup of the basic-memory index database, then terminated three mcp_stdio_watchdog parent processes that own the basic-memory mcp children. Despite sending TERM signals, PID 1677 remained alive and continued running the watchdog wrapper for basic-memory mcp, indicating the termination may not have fully succeeded.

## Facts
- Backed up /Users/davec/.basic-memory/memory.db (57204736 bytes) to /tmp/bm_memory_clean_20260830_122049.db
- Sent TERM to watchdog parent PIDs 1677, 44342, and 46511
- After kill, pgrep still shows PID 1677 alive running mcp_stdio_watchdog.py --ppid 1657 -- /Users/davec/.local/bin/basic-memory mcp
- Hermes agent environment variables and shell snapshot logic visible in process output

## Concepts
- process termination
- mcp_stdio_watchdog
- memory database backup

## Files
- `/Users/davec/.basic-memory/memory.db`
- `/tmp/bm_memory_clean_20260830_122049.db`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Users/davec/.local/bin/basic-memory`

_Importance: 5 · Confidence: 1_
