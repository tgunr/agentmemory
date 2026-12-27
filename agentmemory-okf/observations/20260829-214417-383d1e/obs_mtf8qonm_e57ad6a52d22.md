---
type: discovery
title: Described agent memory tools for session persistence
description: tool_describe introspection of mcp__agentmemory__memory_lesson_save and mcp__agentmemory__memory_save
resource: agentmemory://observation/obs_mtf8qonm_e57ad6a52d22
tags: ["agent memory", "lesson persistence", "tool introspection", "confidence scoring", "project scoping", "discovery"]
timestamp: 2026-08-30T03:19:32.433369+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 2
confidence: 1
---
# Summary

The agent introspected two memory-related tools to understand their schemas before saving session insights. The lesson tool supports confidence-weighted learning with auto-strengthening on duplicates, while the general memory tool persists typed insights using project-scoped canonical identifiers to avoid cross-machine breakage.

## Facts
- mcp__agentmemory__memory_lesson_save saves lessons with confidence scores (0.0-1.0, default 0.5) and supports content, context, project, and tags; duplicate content auto-strengthens existing lessons
- mcp__agentmemory__memory_save saves insights, decisions, or patterns to long-term memory with concepts, content, files, project, and type (pattern, preference, architecture, bug, workflow, or fact)
- Both tools require only the "content" parameter; project must be a stable canonical identifier, not filesystem paths or ad-hoc display names

## Concepts
- agent memory
- lesson persistence
- tool introspection
- confidence scoring
- project scoping

_Importance: 2 · Confidence: 1_
