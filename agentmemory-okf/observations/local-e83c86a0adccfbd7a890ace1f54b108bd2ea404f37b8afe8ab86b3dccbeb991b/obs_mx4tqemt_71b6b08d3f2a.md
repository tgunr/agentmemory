---
type: discovery
title: Tool Schema Discovery: session_search and todo_list
description: Inspecting available tool definitions for session management and tasks
resource: agentmemory://observation/obs_mx4tqemt_71b6b08d3f2a
tags: ["FTS5 search", "conversation history retrieval", "tool schema discovery", "session management", "discovery"]
timestamp: 2026-12-01T15:00:32.789801+00:00
source: agentmemory
session_id: local-e83c86a0adccfbd7a890ace1f54b108bd2ea404f37b8afe8ab86b3dccbeb991b
importance: 3
confidence: 1
---
# Summary

The agent queried the descriptions of available tools to understand how to interact with conversation history and task lists. This provides the technical interface for retrieving past context via the session_search tool.

## Facts
- session_search uses FTS5 for searching past Hermes conversations.
- session_search supports four operational shapes: discovery (query), scroll (session_id + around_message_id), read (session_id alone), and browse (no args).
- session_search parameters include query, limit, sort (newest/oldest), detail (adaptive/full), after, before, and exclude_session_ids.
- session_search results are direct DB messages, not LLM-generated summaries.

## Concepts
- FTS5 search
- conversation history retrieval
- tool schema discovery
- session management

_Importance: 3 · Confidence: 1_
