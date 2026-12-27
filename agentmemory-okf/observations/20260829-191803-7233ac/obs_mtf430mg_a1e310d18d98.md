---
type: Search
title: agentmemory tool search returned 5 memory management MCP tools
description: Post-tool-call observation from tool_search with query about agentmemory create save topic graph memory
resource: agentmemory://observation/obs_mtf430mg_a1e310d18d98
tags: ["agentmemory", "mcp-agentmemory", "memory management", "knowledge graph", "gestión de memoria", "search"]
timestamp: 2026-08-30T01:09:09.733614+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

A tool_search was performed for agentmemory memory creation and graph operations. The search returned five MCP tools under the mcp-agentmemory source covering sketch creation, memory saving, lesson saving, graph querying, and snapshot creation. This provides the agent with available memory management capabilities for the session.

## Facts
- tool_search returned 61 total available results across all queries
- Query "agentmemory create save topic graph memory" matched 5 tools from mcp-agentmemory source
- mcp__agentmemory__memory_sketch_create: creates ephemeral action graphs requiring title parameter
- mcp__agentmemory__memory_save: explicitly saves insights/decisions/patterns to long-term memory requiring content
- mcp__agentmemory__memory_lesson_save: saves lessons with confidence scoring, requires content
- mcp__agentmemory__memory_graph_query: queries knowledge graph for entities and relationships, no required params
- mcp__agentmemory__memory_snapshot_create: creates git-versioned snapshots of memory state, no required params

## Concepts
- agentmemory
- mcp-agentmemory
- memory management
- knowledge graph
- gestión de memoria

_Importance: 4 · Confidence: 1_
