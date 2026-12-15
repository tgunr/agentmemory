---
type: discovery
title: Tool Definition: session_search
description: Capabilities for recalling and navigating past Hermes conversations
resource: agentmemory://observation/obs_muwdr9zi_566dbf12f979
tags: ["FTS5", "session discovery", "context retrieval", "conversation history", "discovery"]
timestamp: 2026-10-06T07:51:45.484008+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 3
confidence: 1
---
# Summary

The agent inspected the documentation for the session_search tool. This tool is essential for temporal reasoning and retrieving context from previous interactions via discovery, scrolling, or direct reading.

## Facts
- Uses FTS5 for full-text search across conversation history.
- Supports four operational modes: discovery (query), scroll (session_id + around_message_id), read (session_id), and browse (no args).
- Can access other profiles using the 'profile' parameter for read-only access.
- Results return actual DB messages rather than LLM-generated summaries.

## Concepts
- FTS5
- session discovery
- context retrieval
- conversation history

_Importance: 3 · Confidence: 1_
