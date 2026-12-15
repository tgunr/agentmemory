---
type: FileRead
title: Read fast-jev __init__.py header
description: Inspecting the fast-jev context engine implementation
resource: agentmemory://observation/obs_mvw8di06_20d7c70f2fdd
tags: ["context compaction", "verbatim pruning", "token management", "fast-jev", "noul scores", "fileread"]
timestamp: 2026-10-31T10:00:46.946801+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 5
confidence: 1
---
# Summary

The user inspected the first 80 lines of the fast-jev plugin's __init__.py. This reveals the engine's design philosophy of verbatim preservation and its scoring-based pruning mechanism for managing context window efficiency.

## Facts
- fast-jev is a "verbatim, prune-only" compaction engine for Hermes.
- It uses "Jev" (noul) scores to decide if tool calls and results should be kept verbatim or dropped.
- It supports TypeSafe System One and OpenRouter Decisions API.
- Configurable via environment variables: JEV_MODEL, JEV_THRESHOLD_PERCENT, JEV_MAX_STATE_TOKENS, etc.
- The core logic is a Python port of fast-jev-compaction by tamaratran.

## Concepts
- context compaction
- verbatim pruning
- token management
- fast-jev
- noul scores

## Files
- `/Users/davec/.hermes/plugins/fast-jev/__init__.py`

_Importance: 5 · Confidence: 1_
