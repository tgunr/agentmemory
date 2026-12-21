---
type: Search
title: Search for agentmemory action item task tools
description: Tool search returned matching agentmemory and todo tools for creating tasks and tracking work.
resource: agentmemory://observation/obs_mtze1qqy_a7d6067b60a4
tags: ["agentmemory MCP", "action items", "typed dependencies", "todo_list plugin", "ephemeral action graph", "event-driven sentinel", "team feed", "search"]
timestamp: 2026-09-13T05:43:29.952575+00:00
source: agentmemory
session_id: 20260913_003358_913bc6
importance: 4
confidence: 1
---
# Summary

The agent searched for tools related to creating agentmemory action items and tasks. The results identified dedicated action and sentinel creation tools, a todo_list plugin for multi-step work, and related sketch and team feed tools.

## Facts
- tool_search query was "create agentmemory action item task" and reported 128 total available tools.
- Matches included mcp__agentmemory__memory_action_create, todo_list, mcp__agentmemory__memory_sketch_create, mcp__agentmemory__memory_team_feed, and mcp__agentmemory__memory_sentinel_create.
- mcp__agentmemory__memory_action_create creates an actionable work item with typed dependencies and requires title.
- todo_list is a plugin tool for tracking multi-step work with 3 or more steps; calling with no parameters reads the current list, list order is priority, and only one item can be in_progress at a time.
- mcp__agentmemory__memory_sketch_create creates an ephemeral action graph for exploratory work, auto-expires after TTL, and can be promoted to permanent actions or discarded; it requires title.
- mcp__agentmemory__memory_sentinel_create creates an event-driven sentinel watching webhook, timer, threshold, pattern, or approval conditions and auto-unblocks gated actions when triggered; it requires name and type.
- mcp__agentmemory__memory_team_feed returns recent shared items from all team members and has no required parameters.

## Concepts
- agentmemory MCP
- action items
- typed dependencies
- todo_list plugin
- ephemeral action graph
- event-driven sentinel
- team feed

_Importance: 4 · Confidence: 1_
