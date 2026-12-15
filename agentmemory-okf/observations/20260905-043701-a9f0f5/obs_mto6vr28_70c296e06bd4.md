---
type: discovery
title: Tool Discovery: session_search
description: Schema and usage patterns for retrieving past conversation history
resource: agentmemory://observation/obs_mto6vr28_70c296e06bd4
tags: ["FTS5 full-text search", "Session discovery", "Context window scrolling", "Cross-profile database access", "discovery"]
timestamp: 2026-09-05T09:37:25.182545+00:00
source: agentmemory
session_id: 20260905_043701_a9f0f5
importance: 5
confidence: 1
---
# Summary

The agent inspected the 'session_search' tool to understand how to recall past conversations and resolve session links. This tool is critical for temporal reasoning and continuity in long-term interactions.

## Facts
- Uses FTS5 for full-text search across session databases.
- Supports four operation modes: discovery (query), scroll (session_id + around_message_id), read (session_id), and browse (no args).
- Allows cross-profile reading via the 'profile' parameter for @session:<profile>/<id> links.
- Results are raw DB messages, not LLM-generated summaries.
- Provides 'adaptive' hydration (full content for top result, anchor only for others) or 'full' hydration.

## Concepts
- FTS5 full-text search
- Session discovery
- Context window scrolling
- Cross-profile database access

_Importance: 5 · Confidence: 1_
