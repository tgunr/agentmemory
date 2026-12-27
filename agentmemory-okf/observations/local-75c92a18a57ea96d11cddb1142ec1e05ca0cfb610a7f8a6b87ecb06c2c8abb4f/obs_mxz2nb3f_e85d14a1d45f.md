---
type: CommandRun
title: MCP server usage scan across Hermes state databases
description: Python script scanned SQLite message tables for mcp__server__ references
resource: agentmemory://observation/obs_mxz2nb3f_e85d14a1d45f
tags: ["MCP server discovery", "SQLite state database", "Hermes messaging", "mcp__命名规范", "commandrun"]
timestamp: 2026-12-22T19:03:10.059458+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A Python script inventoried MCP server usage by scanning Hermes SQLite state databases for mcp__server__ references in message content and tool calls. Cloudflare emerged as the most frequently referenced server, with heavy usage in both root and systems profiles. The scan reveals active MCP usage on 2026-12-22 across multiple servers, providing visibility into which MCP servers are actively invoked.

## Facts
- Command ran via python3 heredoc in ~/.hermes, duration 3689ms, exit code 0
- Scanned 4 state.db databases: root, profiles/default, profiles/systems, profiles/ctc
- Regex pattern: mcp__([A-Za-z0-9_]+)__[A-Za-z0-9_]+ applied to message content + tool_calls
- Top servers by total mentions: cloudflare (1853 root, 795 systems), agentmemory (1383 root, 24 systems), iMCP (657 root, 6 systems)
- Most databases show last mentions on 2026-12-22; some older entries date to 2026-09-05 through 2026-12-14
- Command was auto-approved by a saved 'always' approval for script execution via heredoc

## Concepts
- MCP server discovery
- SQLite state database
- Hermes messaging
- mcp__命名规范

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/default/state.db`
- `~/.hermes/profiles/systems/state.db`
- `~/.hermes/profiles/ctc/state.db`

_Importance: 4 · Confidence: 1_
