---
type: CommandRun
title: Diagnose basic-memory DB state: live DB empty-vs-backup DB with 131 entities
description: Checked live and backup basic-memory SQLite DBs and running MCP processes over SSH to 192.168.88.7
resource: agentmemory://observation/obs_mtg2du3s_38db3708e266
tags: ["SQLite integrity_check", "basic-memory MCP server", "database path mismatch", "lsof file descriptor inspection", "MCP stdio watchdog", "knowledge-graph entity/relation tables", "commandrun"]
timestamp: 2026-08-30T17:09:21.444490+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 6
confidence: 1
---
# Summary

A diagnostic shell command compared the two basic-memory SQLite databases and checked which processes hold the live file open. The live DB path /Users/davec/.basic-memory/memory.db reports zero files scanned for project 'main', while the backup at /Users/davec/.config/basic-memory/memory.db is intact with 131 entities and 8 relations and passes integrity_check. The live DB is actively held open by the basic-memory MCP server (PID 1680), suggesting the MCP server is pointed at the wrong/empty database location or has not been re-scanned.

## Facts
- Live DB path: /Users/davec/.basic-memory/memory.db; project table row is ('main', 0, 1788108510.219282) — last_file_count = 0, i.e. no entities scanned/indexed.
- Backup DB path: /Users/davec/.config/basic-memory/memory.db contains 8 relations and 131 entities; PRAGMA integrity_check returned "ok" (safe for read-only use).
- lsof shows live DB held open by PID 1680 (python3.1), 9 file descriptors (u mode), size 57,204,736 bytes on device 1,17 node 24467819.
- Running processes: PID 1680 = /Users/davec/.local/bin/basic-memory mcp (uv tool python); PID 1677 = /Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py --ppid 1657 spawning basic-memory mcp.
- Command was executed remotely over SSH as davec@192.168.88.7 via hermes ControlMaster socket, with cwd /Users/davec/.startup; output truncated at end.
- Live vs backup discrepancy indicates the MCP server's active DB (empty, last_file_count 0) differs from the populated backup DB with 131 entities.

## Concepts
- SQLite integrity_check
- basic-memory MCP server
- database path mismatch
- lsof file descriptor inspection
- MCP stdio watchdog
- knowledge-graph entity/relation tables

## Files
- `/Users/davec/.basic-memory/memory.db`
- `/Users/davec/.config/basic-memory/memory.db`
- `/Users/davec/.local/bin/basic-memory`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`

_Importance: 6 · Confidence: 1_
