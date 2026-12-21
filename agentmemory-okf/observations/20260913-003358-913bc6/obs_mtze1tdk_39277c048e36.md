---
type: discovery
title: Described memory_action_create tool schema
description: Agent Memory MCP tool for creating actionable work items with dependencies
resource: agentmemory://observation/obs_mtze1tdk_39277c048e36
tags: ["Agent Memory MCP", "memory_action_create", "actionable work items", "dependency tracking", "discovery"]
timestamp: 2026-09-13T05:43:33.363898+00:00
source: agentmemory
session_id: 20260913_003358_913bc6
importance: 2
confidence: 1
---
# Summary

The agent inspected the schema for an Agent Memory action-creation tool. This metadata is useful for creating tracked work items and expressing dependencies between tasks.

## Facts
- Tool name: mcp__agentmemory__memory_action_create
- Description: Create an actionable work item with typed dependencies; actions track what agents need to do and how work items relate.
- Parameters include description, parentId, priority (1-10, 10 highest), project, requires, tags, and title.
- requires is a comma-separated list of action IDs that must complete before this action; parentId supports hierarchical actions; project is a project path; tags are comma-separated.
- Only title is required.

## Concepts
- Agent Memory MCP
- memory_action_create
- actionable work items
- dependency tracking

_Importance: 2 · Confidence: 1_
