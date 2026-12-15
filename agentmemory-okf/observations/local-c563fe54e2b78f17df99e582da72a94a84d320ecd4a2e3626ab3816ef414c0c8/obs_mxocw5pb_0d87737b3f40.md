---
type: discovery
title: Tool Description: session_search
description: Exploring session_search tool capabilities and usage patterns
resource: agentmemory://observation/obs_mxocw5pb_0d87737b3f40
tags: ["FTS5", "session discovery", "conversation lineage", "message scrolling", "adaptive hydration", "discovery"]
timestamp: 2026-12-15T07:04:31.199540+00:00
source: agentmemory
session_id: local-c563fe54e2b78f17df99e582da72a94a84d320ecd4a2e3626ab3816ef414c0c8
importance: 3
confidence: 1
---
# Summary

The agent retrieved the definition for the session_search tool. This tool is critical for accessing conversation history, enabling discovery of past sessions, scrolling through message windows, and searching within specific conversation lineages.

## Facts
- session_search uses FTS5 for searching past Hermes conversations
- Supports five usage shapes: discovery (query), scroll (session_id + around_message_id), internal search (query + session_id), full read (session_id), and browse (no args)
- Discovery shape uses 'adaptive' or 'full' detail modes to manage hydration
- Supports temporal bounds using 'after' and 'before' parameters with ISO dates or relative durations (e.g., 7d, 24h)
- Provides 'link' values for verbatim inline session referencing

## Concepts
- FTS5
- session discovery
- conversation lineage
- message scrolling
- adaptive hydration

_Importance: 3 · Confidence: 1_
