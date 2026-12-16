---
type: discovery
title: Tool Discovery: session_search
description: Detailed specification of the session_search tool
resource: agentmemory://observation/obs_mwz3zce0_fc845ad8f298
tags: ["FTS5", "session discovery", "conversation history search", "context retrieval", "discovery"]
timestamp: 2026-11-27T15:00:48.888390+00:00
source: agentmemory
session_id: local-aa885a835849a59d1e60d10489cb5adfb6225048ff2dff5bdaed1457f0929a1d
importance: 3
confidence: 1
---
# Summary

The agent inspected the definition of the session_search tool to understand how to retrieve and navigate past conversation history. This allows the agent to perform exploratory recall and provide context from previous interactions.

## Facts
- session_search uses FTS5 to search past Hermes conversations.
- The tool supports four operational shapes: discovery (query), scroll (session_id + around_message_id), read (session_id), and browse (no args).
- Discovery shape parameters include query, limit, sort (newest/oldest), detail (adaptive/full), after, before, and exclude_session_ids.
- Scroll shape parameters include session_id, around_message_id, and window size (1-20).
- Search results are actual DB messages and do not involve LLM generation.

## Concepts
- FTS5
- session discovery
- conversation history search
- context retrieval

_Importance: 3 · Confidence: 1_
