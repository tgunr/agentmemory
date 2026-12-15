---
type: discovery
title: Search tool capabilities discovery
description: Exploring tools for retrieving past conversation history and session context
resource: agentmemory://observation/obs_mvulykm7_fcd3c34bb0eb
tags: ["FTS5 search", "conversation history", "memory recall", "session management", "discovery"]
timestamp: 2026-10-30T06:45:32.764979+00:00
source: agentmemory
session_id: 20261030_014458_fc51f2
importance: 3
confidence: 1
---
# Summary

The agent searched for tools to access past conversation history. It identified session_search for direct conversation retrieval and memory_recall for searching observation-based context.

## Facts
- session_search tool allows discovery via query, scrolling via session_id + message_id, or full reading via session_id.
- session_search uses FTS5 for searching Hermes conversations.
- mcp__agentmemory__memory_recall allows searching past session observations for decisions or file modifications.

## Concepts
- FTS5 search
- conversation history
- memory recall
- session management

_Importance: 3 · Confidence: 1_
