---
type: CommandRun
title: Inspected agentmemory binary state store contents
description: Ran python3 script to parse and list memory entries from mem%3Amemories.bin
resource: agentmemory://observation/obs_mxu5oh3o_3e314145ec1d
tags: ["agentmemory state store", "JSON binary parsing", "mcp-router", "BM25 recall", "vector recall", "embedding model evaluation", "commandrun"]
timestamp: 2026-12-19T08:29:12.468363+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 3
confidence: 1
---
# Summary

A terminal command parsed the agentmemory binary state store and dumped a summary of all stored memories. The output reveals the system's testing history, including integration tests, recall pipeline verification, mcp-router configuration, and embedding model notes, spanning May to July 2026.

## Facts
- Command: python3 heredoc loading /home/davec/data/agentmemory/state_store.db/mem%3Amemories.bin using json.JSONDecoder().raw_decode
- Script printed each memory key, createdAt date (first 10 chars), and truncated title/content (70 chars)
- 18 memory entries listed, dates ranging from 2026-05-21 to 2026-07-02
- Entries cover kilo integration tests, BM25/vector recall tests, mcp-router install and LaunchAgent config, agentmemory health checks, debugging session, mxbai-embedding evaluation, Cloudflare DNS zone for polymicro.net
- Exit code 0, duration 2328 ms; command was flagged for heredoc script execution and auto-approved via saved 'always' rule

## Concepts
- agentmemory state store
- JSON binary parsing
- mcp-router
- BM25 recall
- vector recall
- embedding model evaluation

## Files
- `/home/davec/data/agentmemory/state_store.db/mem%3Amemories.bin`

_Importance: 3 · Confidence: 1_
