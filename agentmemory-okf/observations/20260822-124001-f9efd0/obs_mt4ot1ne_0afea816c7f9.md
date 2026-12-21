---
type: CommandRun
title: Diagnose processes holding ~/.hermes/state.db open
description: lsof/ps/sqlite inspection of Hermes state DB and running Hermes processes
resource: agentmemory://observation/obs_mt4ot1ne_0afea816c7f9
tags: ["SQLite concurrent access / file locking", "lsof file descriptor inspection", "SQLite FTS index migration/trash tables", "Hermes agent runtime processes", "Electron desktop app processes", "MCP stdio watchdog", "commandrun"]
timestamp: 2026-08-22T18:03:48.503052+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 5
confidence: 1
---
# Summary

A diagnostic command enumerated which processes hold the Hermes state database open and what Hermes components are running. The DB (~604 MB) is opened by multiple python processes simultaneously, alongside a long-running Hermes server, a 'develop' profile server, the TUI node process, the Electron desktop app, and an MCP stdio watchdog. This matters for diagnosing DB locking/concurrency or a partially demoted FTS index, since the intended sqlite inspection output was lost to truncation and must be re-run.

## Facts
- ~/.hermes/state.db is 604323840 bytes (~604 MB), inode 565417564, and is held open by many python3 FDs across at least 5 processes: PIDs 788, 7260, 22248, 22346, 61127
- PID 788 is the main Hermes server: `python -m hermes_cli.main serve --host 127.0.0.1 --port 0` (~1:31 CPU)
- PID 1294 is a second server: `python -m hermes_cli.main --profile develop serve --host 127.0.0.1 --port 0`
- PID 22345 is the TUI: `node --expose-gc ~/.hermes/hermes-agent/ui-tui/dist/entry.js`
- Hermes desktop app (Electron) is running: Hermes Helper (Renderer) PID 110 from ~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- MCP watchdog process running: tools/mcp_stdio_watchdog.py with uvx mcp-atlassian==0.11.12 (PID 22395, ppid 22276)
- The sqlite3 read-only inspection of messages_fts schema, fts_v22_trash tables, and state_meta fts/rebuild markers was issued but its output was truncated/not shown

## Concepts
- SQLite concurrent access / file locking
- lsof file descriptor inspection
- SQLite FTS index migration/trash tables
- Hermes agent runtime processes
- Electron desktop app processes
- MCP stdio watchdog

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/hermes-agent/ui-tui/dist/entry.js`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`

_Importance: 5 · Confidence: 1_
