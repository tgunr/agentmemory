---
type: CommandRun
title: Query MCP tool call history from Hermes state.db
description: SQLite query on ~/.hermes/state.db for zen/redmine/docmost/ollama_router calls
resource: agentmemory://observation/obs_mxz2tugt_289b43a56b1b
tags: ["SQLite database query", "MCP (Model Context Protocol) server tool calls", "Hermes state database", "commandrun"]
timestamp: 2026-12-22T19:08:15.101040+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A Python script queried ~/.hermes/state.db to enumerate assistant tool calls involving MCP servers (zen, redmine, docmost, ollama_router). It found 24 matching call rows across 10 sessions, with session titles including Docmost deployment, workday reminders, and architecture design. The heredoc command was flagged but auto-approved by the user's saved preference.

## Facts
- 24 call rows matched the MCP server pattern in the messages table
- Query targeted ~/.hermes/state.db using Python sqlite3 with regex on tool_calls column
- Docmost deployment session had 6 calls; Zen/Redmine/Ollama sessions had 1-4 calls each
- Command duration was 1955ms with exit code 0 and no error
- Command was flagged for heredoc script execution and auto-approved via saved 'always' approval

## Concepts
- SQLite database query
- MCP (Model Context Protocol) server tool calls
- Hermes state database

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
