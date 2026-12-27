---
type: CommandRun
title: Aggregated memory usage of MCP server processes
description: Executed ps and Python to sum process counts and RSS by server name
resource: agentmemory://observation/obs_mxz2jow1_84952eb63b55
tags: ["process memory profiling", "ps RSS aggregation", "MCP server processes", "execute_code", "commandrun"]
timestamp: 2026-12-22T19:00:21.313598+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A Python execute_code snippet ran ps and aggregated RSS by server process name. The output shows ollama-router as the largest single memory consumer at 987 MB, followed by docmost and agentmemory. This helps identify which MCP or auxiliary server processes consume the most memory.

## Facts
- Command filtered processes matching standalone.mjs, docmost-mcp, redmine-mcp, zen-mcp-server, ollama_router, basic-memory, and sequential-thinking, excluding grep.
- ollama-router had 1 process using 987 MB RSS.
- docmost had 4 processes using 321 MB RSS.
- agentmemory had 4 processes using 206 MB RSS.
- redmine had 3 processes using 164 MB RSS.
- basic-memory had 1 process using 158 MB RSS.
- zen had 2 processes using 93 MB RSS.
- sequential-thinking had 1 process using 58 MB RSS.
- Command exited 0 with stdout captured at 315 bytes and duration_seconds 0.43.

## Concepts
- process memory profiling
- ps RSS aggregation
- MCP server processes
- execute_code

_Importance: 4 · Confidence: 1_
