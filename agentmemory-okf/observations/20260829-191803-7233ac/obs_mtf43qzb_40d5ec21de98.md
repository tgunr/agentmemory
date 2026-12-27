---
type: Search
title: Memory graph query returns relationship edges
description: mcp__agentmemory__memory_graph_query with empty input
resource: agentmemory://observation/obs_mtf43qzb_40d5ec21de98
tags: ["memory graph query", "knowledge graph edges", "related_to", "causes", "search"]
timestamp: 2026-08-30T01:09:43.850325+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 3
confidence: 1
---
# Summary

A memory graph query was executed with empty input, returning relationship edges between nodes in the agent's memory graph. The edges include "related_to" and "causes" types with weights from 0.7 to 0.9, all linked to specific source observation IDs created on 2026-07-16. The result was truncated, suggesting a larger underlying graph structure.

## Facts
- Tool called: mcp__agentmemory__memory_graph_query with input {}
- Result contains edges of type "related_to" and "causes" with weights 0.7-0.9
- Edges reference source observation IDs including obs_mrnlyl8m_50bdc1648318, obs_mrnm12zi_589c23cb9037, obs_mrnm2lus_7473739baf51
- Edge creation timestamps are around 2026-07-16T18:25:xx UTC
- Output was truncated, indicating a larger graph result set

## Concepts
- memory graph query
- knowledge graph edges
- related_to
- causes

_Importance: 3 · Confidence: 1_
