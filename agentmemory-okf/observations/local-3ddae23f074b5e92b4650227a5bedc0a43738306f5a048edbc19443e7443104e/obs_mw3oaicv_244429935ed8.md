---
type: discovery
title: Tool Definitions Discovery
description: Inspecting MCP tools for NextCloud and AgentMemory
resource: agentmemory://observation/obs_mw3oaicv_244429935ed8
tags: ["MCP tools", "VTODO", "semantic memory recall", "task prioritization", "discovery"]
timestamp: 2026-11-05T15:00:44.523499+00:00
source: agentmemory
session_id: local-3ddae23f074b5e92b4650227a5bedc0a43738306f5a048edbc19443e7443104e
importance: 3
confidence: 1
---
# Summary

The agent inspected the capabilities of available MCP tools. This includes calendar management via NextCloud and context retrieval/task prioritization via the agentmemory system.

## Facts
- mcp__NextCloud__calendar_list_events allows listing events within an ISO date range.
- mcp__NextCloud__tasks_list_calendars retrieves calendars supporting VTODO tasks.
- mcp__agentmemory__memory_frontier provides a prioritized list of unblocked actionable tasks.
- mcp__agentmemory__memory_recall enables semantic search over past session observations.

## Concepts
- MCP tools
- VTODO
- semantic memory recall
- task prioritization

_Importance: 3 · Confidence: 1_
