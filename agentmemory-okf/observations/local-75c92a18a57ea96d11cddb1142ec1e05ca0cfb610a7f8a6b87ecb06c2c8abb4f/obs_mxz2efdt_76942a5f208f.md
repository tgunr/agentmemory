---
type: CommandRun
title: Inspected Hermes tool registry and request dump
description: Compared system-prompt tools with the latest request dump for Hermes task local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
resource: agentmemory://observation/obs_mxz2efdt_76942a5f208f
tags: ["Hermes agent tooling", "SQLite state.db inspection", "request dump comparison", "tool registry availability", "MCP tool namespacing", "commandrun"]
timestamp: 2026-12-22T18:56:15.713355+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

An inspection of Hermes configuration and session data showed the active system prompt exposes 41 tools, while the latest request payload exposes only 36. The discrepancy is entirely five non-MCP tools, with no MCP tools present in either context. This matters for diagnosing why certain tools may be unavailable in a request.

## Facts
- Terminal command ran Python via heredoc in ~/.hermes, reading sqlite3 state.db and the latest session request dump for task local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f.
- System prompt contained 41 tools and zero MCP-prefixed tool names.
- The latest request dump contained 36 tools and zero MCP-prefixed tool names.
- The dump omitted web_search_plus and whiteboard_create, whiteboard_list, whiteboard_propose, and whiteboard_read relative to the system prompt.
- Command exited 0 with no error; the heredoc script execution was flagged and auto-approved by a previously saved always approval.

## Concepts
- Hermes agent tooling
- SQLite state.db inspection
- request dump comparison
- tool registry availability
- MCP tool namespacing

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
