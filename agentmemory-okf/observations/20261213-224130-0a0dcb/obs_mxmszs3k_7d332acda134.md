---
type: discovery
title: Tool Definitions for Agent Memory
description: Inspection of mcp__agentmemory tools
resource: agentmemory://observation/obs_mxmszs3k_7d332acda134
tags: ["long-term memory", "confidence decay", "agent-scoped memory", "canonical project identifier", "MCP", "discovery"]
timestamp: 2026-12-14T04:59:41.696464+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 5
confidence: 1
---
# Summary

The agent inspected the descriptions and schemas for the agent memory tools. This provides the capability to persist lessons learned and architectural decisions for future sessions.

## Facts
- mcp__agentmemory__memory_lesson_save: Saves lessons with confidence scores (0.0-1.0) that decay over time; duplicate content auto-strengthens existing lessons.
- mcp__agentmemory__memory_save: Saves insights, decisions, or patterns to long-term memory with support for agent-scoped or shared memory.
- Memory types include: pattern, preference, architecture, bug, workflow, or fact.
- Memory scoping requires a stable canonical project identifier, not filesystem paths.

## Concepts
- long-term memory
- confidence decay
- agent-scoped memory
- canonical project identifier
- MCP

_Importance: 5 · Confidence: 1_
