---
type: discovery
title: MCP agent memory tools described
description: tool_describe output for memory_save and memory_lesson_save
resource: agentmemory://observation/obs_mtf7bsll_2951b61c4a0b
tags: ["AI agent memory management", "lesson confidence scoring and decay", "long-term memory persistence", "discovery"]
timestamp: 2026-08-30T02:39:58.086410+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 2
confidence: 1
---
# Summary

The tool_describe call returned schemas for two MCP agent memory tools. memory_lesson_save handles lesson learning with confidence decay/reinforcement, while memory_save persists explicit insights with typed categorization. Both require a consistent project identifier across sessions for proper scoping.

## Facts
- mcp__agentmemory__memory_lesson_save saves lessons with confidence scores 0.0-1.0 (default 0.5); duplicate content auto-strengthens existing lessons
- mcp__agentmemory__memory_save saves insights/decisions/patterns to long-term memory with types: pattern, preference, architecture, bug, workflow, fact
- memory_save requires a project parameter matching the session start value; filesystem paths or ad-hoc names silently break project scoping
- memory_lesson_save parameters: content (required), confidence, context, project, tags
- memory_save parameters: content (required), concepts, files, project, type

## Concepts
- AI agent memory management
- lesson confidence scoring and decay
- long-term memory persistence

_Importance: 2 · Confidence: 1_
