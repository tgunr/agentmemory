---
type: discovery
title: Inspect Agent Memory State Store
description: Exploration of binary data files in the agent's state store
resource: agentmemory://observation/obs_mxomjujx_c4127e0a840f
tags: ["state store", "binary serialization", "graph nodes", "agent memory", "discovery"]
timestamp: 2026-12-15T11:34:53.037025+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

The agent executed a Python script to inspect the contents and structure of its local state store. This revealed the scale of the memory system and the specific file naming conventions used for sessions, memories, and graph nodes.

## Facts
- State store directory contains 10,577 .bin files.
- Memory files include sessions (3.9MB), memories (32.1MB), summaries (7.8MB), and graph nodes (9.4MB).
- Data is stored in JSON-like binary format with keys for sessions, memories, summaries, nodes, and observations.
- Memory entries contain structured fields like concepts, content, createdAt, and files.

## Concepts
- state store
- binary serialization
- graph nodes
- agent memory

## Files
- `~/data/agentmemory/data/state_store.db/mem%3Asessions.bin`
- `~/data/agentmemory/data/state_store.db/mem%3Amemories.bin`
- `~/data/agentmemory/data/state_store.db/mem%3Asummaries.bin`
- `~/data/agentmemory/data/state_store.db/mem%3Agraph%3Anodes.bin`

_Importance: 5 · Confidence: 1_
