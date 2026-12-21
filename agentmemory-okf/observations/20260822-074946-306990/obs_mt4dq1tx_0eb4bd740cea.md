---
type: CommandRun
title: Checked basic-memory CLI and Hermes logs for recent usage
description: Diagnostic shell command probing basic-memory availability, MCP_Local directory, and Hermes logs
resource: agentmemory://observation/obs_mt4dq1tx_0eb4bd740cea
tags: ["basic-memory CLI", "MCP server", "agentmemory MCP tools", "Hermes logs", "SQLite state.db", "commandrun"]
timestamp: 2026-08-22T12:53:32.994445+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 3
confidence: 1
---
# Summary

A shell command was run to determine whether basic-memory had been used recently and whether it was installed as an MCP server. It confirmed the basic-memory CLI binary exists but found no basic-memory entry in MCP_Local, while agentmemory tooling was present in Hermes logs. This suggests basic-memory may be used via its CLI rather than as a configured local MCP server.

## Facts
- basic-memory CLI exists at /Users/davec/.local/bin/basic-memory and exposes commands: status, reset, reindex, doctor, mcp, orphans, format, plus others.
- No basic-memory directory found under /Users/davec/MCP_Local/; that directory contains agentmemory, docmost-mcp, mcp-ollama-router, turboquant-mlx, turboquant-mlx-work, and zen-mcp-server.
- ~/.hermes/logs/ contains agent.log (about 4.6MB, modified Aug 22 07:53) plus rotated logs agent.log.1 and agent.log.2.
- Agentmemory-related log files found: /Users/davec/.hermes/agentmemory_observer_debug.log and profile logs action-skills-install-agentmemory-mcp-tools-22fa7cee.log and action-skills-uninstall-agentmemory-mcp-tools-22fa7cee.log.
- The command was a read-only diagnostic check, not a mutation of any state.

## Concepts
- basic-memory CLI
- MCP server
- agentmemory MCP tools
- Hermes logs
- SQLite state.db

## Files
- `/Users/davec/.local/bin/basic-memory`
- `/Users/davec/MCP_Local`
- `/Users/davec/.hermes/logs`
- `/Users/davec/.hermes/agentmemory_observer_debug.log`
- `/Users/davec/.hermes/profiles/ai/logs/action-skills-install-agentmemory-mcp-tools-22fa7cee.log`
- `/Users/davec/.hermes/profiles/ai/logs/action-skills-uninstall-agentmemory-mcp-tools-22fa7cee.log`

_Importance: 3 · Confidence: 1_
