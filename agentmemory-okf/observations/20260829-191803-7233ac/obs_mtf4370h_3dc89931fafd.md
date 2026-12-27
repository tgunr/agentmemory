---
type: CommandRun
title: Describe MCP agent memory tools
description: tool_describe returned schemas for memory_save, memory_lesson_save, memory_graph_query
resource: agentmemory://observation/obs_mtf4370h_3dc89931fafd
tags: ["long-term memory", "knowledge graph", "MCP agent memory", "commandrun"]
timestamp: 2026-08-30T01:09:18.013502+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 3
confidence: 1
---
# Summary

The agent invoked tool_describe to retrieve the parameter schemas for three memory-related MCP tools. The output defines capabilities for persisting memories, tracking lessons with confidence decay/reinforcement, and traversing a knowledge graph. This establishes the available long-term memory primitives for the coding agent.

## Facts
- mcp__agentmemory__memory_save explicitly saves insights, decisions, or patterns to long-term memory; requires content field
- mcp__agentmemory__memory_lesson_save saves lessons with confidence scores (0.0-1.0, default 0.5); duplicate content auto-strengthens existing lessons
- mcp__agentmemory__memory_graph_query queries the knowledge graph with max BFS depth 3 (max 5), optional nodeType filter, query string, and startNodeId
- All three tools accept a project parameter for stable canonical project scoping

## Concepts
- long-term memory
- knowledge graph
- MCP agent memory

_Importance: 3 · Confidence: 1_
