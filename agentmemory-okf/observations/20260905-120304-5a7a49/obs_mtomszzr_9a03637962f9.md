---
type: discovery
title: Discover memory_action_create tool
description: Inspecting the MCP agentmemory tool schema
resource: agentmemory://observation/obs_mtomszzr_9a03637962f9
tags: ["task dependency management", "hierarchical task tracking", "MCP", "agent memory", "discovery"]
timestamp: 2026-09-05T17:03:10.641451+00:00
source: agentmemory
session_id: 20260905_120304_5a7a49
importance: 5
confidence: 1
---
# Summary

The agent inspected the schema for the memory_action_create tool. This tool is used to manage tasks and dependencies within the agent's memory system, enabling structured workflow tracking.

## Facts
- Tool mcp__agentmemory__memory_action_create allows creating actionable work items
- Supports hierarchical structure via parentId
- Supports dependency tracking via requires (comma-separated action IDs)
- Parameters include title (required), description, priority (1-10), project, tags, and dependencies

## Concepts
- task dependency management
- hierarchical task tracking
- MCP
- agent memory

_Importance: 5 · Confidence: 1_
