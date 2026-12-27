---
type: FileRead
title: am.py CLI search/status/grep functions exposed
description: Lines 80-200 of ~/.hermes/scripts/am.py via sed
resource: agentmemory://observation/obs_mtg0j0an_8bd591d76ef7
tags: ["AgentMemory CLI", "semantic search", "kilo/hermes sources", "session_id lookup", "fileread"]
timestamp: 2026-08-30T16:17:23.515412+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

Read lines 80-200 of the Hermes am.py CLI tool, revealing three subcommands: search (semantic query against AgentMemory with source scoping), status (health check and approximate index counts for kilo/hermes), and grep (fetch a session by ID via session_id facts). This exposes how the CLI wraps the AgentMemory HTTP API for memory retrieval and debugging.

## Facts
- File: ~/.hermes/scripts/am.py
- cmd_search posts to /agentmemory/search with query, limit, optional concepts/source filter; supports kilo or hermes sources
- cmd_status calls /agentmemory/livez and approximates indexed counts for kilo and hermes via source-scoped searches
- cmd_grep fetches past sessions by session_id using semantic search scoped to session_id: token, deduplicating by observation id
- AM search results include observation with facts, concepts; src derived from concepts (kilo/hermes/am)
- Output formatting shows title-ish line (# prefix), session_id/resource links, and snippet of facts

## Concepts
- AgentMemory CLI
- semantic search
- kilo/hermes sources
- session_id lookup

## Files
- `~/.hermes/scripts/am.py`

_Importance: 5 · Confidence: 1_
