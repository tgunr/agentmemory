---
type: CommandRun
title: Inspected basic-memory config and AM export endpoint
description: Checked ~/.basic-memory/config.json and /agentmemory/export capability
resource: agentmemory://observation/obs_mtg0cppx_3106448ddadb
tags: ["basic-memory configuration", "sqlite database backend", "semantic search embeddings", "agentmemory export", "commandrun"]
timestamp: 2026-08-30T16:12:29.874945+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 3
confidence: 1
---
# Summary

Inspected the basic-memory configuration and tested the agentmemory export endpoint. The config shows a local SQLite-backed setup with fastembed semantic search, while the export endpoint returned nothing, indicating export capabilities may not be available or configured.

## Facts
- basic-memory uses sqlite database backend with semantic search enabled
- Semantic embeddings use fastembed provider with bge-small-en-v1.5 model
- Default project "main" located at /Users/davec/basic-memory with local mode
- AGENTMEMORY export endpoint at http://127.0.0.1:3111/agentmemory/export returned no data

## Concepts
- basic-memory configuration
- sqlite database backend
- semantic search embeddings
- agentmemory export

## Files
- `~/.basic-memory/config.json`

_Importance: 3 · Confidence: 1_
