---
type: discovery
title: Discover Agent Memory Tools
description: Inspection of memory frontier and next-action tools
resource: agentmemory://observation/obs_mvv1hisv_78068daaada3
tags: ["task prioritization", "dependency resolution", "actionable frontier", "agent memory", "discovery"]
timestamp: 2026-10-30T14:00:11.117268+00:00
source: agentmemory
session_id: local-322dca4000fd653e6f1fda146974665f38b61e17af9f79333d32b15327b89fdc
importance: 5
confidence: 1
---
# Summary

The agent discovered two tools in the agentmemory MCP for managing task execution. These tools allow for retrieving either a prioritized list of unblocked work (frontier) or the single most optimal next step.

## Facts
- mcp__agentmemory__memory_frontier retrieves unblocked actions ranked by priority and urgency
- mcp__agentmemory__memory_frontier supports filtering by agentId, limit, and project
- mcp__agentmemory__memory_next retrieves the single highest-scored next action based on dependency, priority, and recency
- mcp__agentmemory__memory_next supports filtering by agentId and project

## Concepts
- task prioritization
- dependency resolution
- actionable frontier
- agent memory

_Importance: 5 · Confidence: 1_
