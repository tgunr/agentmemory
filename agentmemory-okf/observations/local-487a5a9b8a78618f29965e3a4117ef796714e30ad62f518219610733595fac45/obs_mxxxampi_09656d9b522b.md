---
type: CommandRun
title: SQLite query searches Hermes state DB for "powder"
description: Searched retired Hermes state database for messages containing "powder"
resource: agentmemory://observation/obs_mxxxampi_09656d9b522b
tags: ["sqlite3 database query", "Hermes state database", "full-text search", "commandrun"]
timestamp: 2026-12-21T23:45:34.326932+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 4
confidence: 1
---
# Summary

A terminal command queried a retired Hermes state database using sqlite3 to find all messages containing the word "powder". The search returned several sessions discussing machining topics (powdery chips in wood) and shellac processing (grinding shellac flakes to powder). The operation completed successfully in 183ms, demonstrating retrieval of historical content from archived Hermes conversation data.

## Facts
- Tool used: terminal running sqlite3 against ~/.hermes/_retired/cc-20261214_003945/state.db
- Query selected DISTINCT session_id, title, timestamp, role, and content snippets where content LIKE '%powder%'
- Results included machining discussions about powdery chips in wood and shellac grinding to produce fine powder
- Command completed successfully in 183ms with no errors
- Matched sessions included bdfb2d7c-28e8-404c-a670-921b0f807430 and 20260727_113928_cad9f8

## Concepts
- sqlite3 database query
- Hermes state database
- full-text search

## Files
- `~/.hermes/_retired/cc-20261214_003945/state.db`

_Importance: 4 · Confidence: 1_
