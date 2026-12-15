---
type: discovery
title: Tool Definition: session_search
description: Detailed capabilities and parameters for searching conversation history
resource: agentmemory://observation/obs_mwwj7qef_9605a22e06ef
tags: ["FTS5", "conversation history retrieval", "session discovery", "message window scrolling", "discovery"]
timestamp: 2026-11-25T19:43:56.007100+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 1
---
# Summary

The agent retrieved the technical specification for the `session_search` tool. This tool allows for deep retrieval of past conversation context through keyword search, temporal filtering, and message window scrolling.

## Facts
- Uses FTS5 for searching past Hermes conversations.
- Supports four modes: discovery (query), scroll (session_id + around_message_id), read (session_id), and browse (no args).
- Discovery shape parameters include: query, limit, sort (newest/oldest), detail (adaptive/full), after, before, and exclude_session_ids.
- Scroll shape parameters include: session_id, around_message_id, and window (default 5, max 20).
- Results return actual DB messages, not LLM-generated summaries.

## Concepts
- FTS5
- conversation history retrieval
- session discovery
- message window scrolling

_Importance: 3 · Confidence: 1_
