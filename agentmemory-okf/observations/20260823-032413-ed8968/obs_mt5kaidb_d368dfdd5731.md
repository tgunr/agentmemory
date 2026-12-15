---
type: FileRead
title: Read state schema definitions
description: /Users/davec/MCP_Local/agentmemory/src/state/schema.ts
resource: agentmemory://observation/obs_mt5kaidb_d368dfdd5731
tags: ["KV schema", "Graph indexing", "Namespace partitioning", "Event loop optimization", "Multi-tenant team data", "fileread"]
timestamp: 2026-08-23T08:45:11.420061+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 7
confidence: 1
---
# Summary

The user inspected the core key-value schema used to organize agent memory. The schema reveals an architecture optimized for large-scale graph data to avoid timeouts and event loop blocking during heavy enumeration tasks.

## Facts
- Defines the KV key namespace structure for the agent memory system.
- Includes namespaces for sessions, observations, memories, summaries, config, metrics, health, embeddings, bm25Index, relations, profiles, and Claude bridge.
- Implements graph storage via graphNodes, graphEdges, and a graphSnapshot.
- Uses targeted indexes (graphNameIndex, graphEdgeKey, graphNodeDegree) to avoid O(n) scans and prevent worker event loop blocking during large graph operations (75K+ nodes).
- Supports team-based partitioning: teamShared, teamUsers, and teamProfile.

## Concepts
- KV schema
- Graph indexing
- Namespace partitioning
- Event loop optimization
- Multi-tenant team data

## Files
- `/Users/davec/MCP_Local/agentmemory/src/state/schema.ts`

_Importance: 7 · Confidence: 1_
