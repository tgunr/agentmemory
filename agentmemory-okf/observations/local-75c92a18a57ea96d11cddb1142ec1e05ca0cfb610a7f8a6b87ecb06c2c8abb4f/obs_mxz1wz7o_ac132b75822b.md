---
type: CommandRun
title: Hermes state.db message statistics query failed
description: Python SQLite diagnostic script errored with IndexError while aggregating MCP tool usage
resource: agentmemory://observation/obs_mxz1wz7o_ac132b75822b
tags: ["SQLite", "MCP tool usage", "state.db", "IndexError", "commandrun"]
timestamp: 2026-12-22T18:42:41.604454+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A diagnostic Python script queried multiple Hermes state.db SQLite databases to count messages and sessions and to aggregate MCP tool usage by server. The root state.db holds 118,381 messages across 1,553 sessions; profiles/systems holds 9,778 messages across 80 sessions; the default and ctc profiles are nearly empty. The script crashed because the SQL LIKE pattern 'mcp__%' matches names lacking a literal '__', so name.split('__')[1] raised IndexError before any MCP usage summary could be printed.

## Facts
- state.db: 118381 messages, range 1749670299.0 .. 1797964960.3472257, 1553 sessions
- profiles/systems/state.db: 9778 messages, range 1782259575.1509051 .. 1797619997.790003, 80 sessions
- profiles/default/state.db: 0 messages, 0 sessions
- profiles/ctc/state.db: 9 messages, range 1797527527.188158 .. 1797527914.519688, 3 sessions
- Script failed with IndexError: list index out of range at line 12 (s=name.split('__')[1])
- SQL LIKE 'mcp__%' pattern can match tool names without a literal '__' separator, causing the split to fail
- Command was flagged for script execution via heredoc and auto-approved by a saved 'always' approval; exit_code 1, duration 1075ms

## Concepts
- SQLite
- MCP tool usage
- state.db
- IndexError

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/systems/state.db`
- `~/.hermes/profiles/default/state.db`
- `~/.hermes/profiles/ctc/state.db`

_Importance: 4 · Confidence: 1_
