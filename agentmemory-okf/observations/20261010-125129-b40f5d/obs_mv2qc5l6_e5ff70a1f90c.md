---
type: discovery
title: session_search tool interface described
description: tool_describe returned full parameter schema for session_search
resource: agentmemory://observation/obs_mv2qc5l6_e5ff70a1f90c
tags: ["session_search", "Hermes sessions", "FTS5 search", "tool interface discovery", "discovery"]
timestamp: 2026-10-10T18:30:32.005749+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 5
confidence: 1
---
# Summary

The agent invoked tool_describe on session_search to learn its capabilities. The tool enables searching, scrolling, and reading Hermes conversation history stored in a database, with results referenced verbatim via inline link values. This interface knowledge lets the agent answer questions about past conversations without generating LLM-simulated history.

## Facts
- session_search supports four shapes: query-based discovery, scroll around a message anchor, read whole session by session_id, and browse recent sessions
- Search uses FTS5 full-text search against Hermes conversation history only, returning actual DB messages not LLM output
- Discovery parameters include query, limit (default 3, max 10), sort (newest/oldest), detail (adaptive/full), after, before, exclude_session_ids (cap 20)
- Scroll shape requires session_id paired with around_message_id; window clamped to [1, 20] with default 5
- role_filter defaults to 'user,assistant'; can include 'tool' for debugging tool output
- @session:<profile>/<id> links resolve by splitting on '/' into profile and id segments; link values are written verbatim inline

## Concepts
- session_search
- Hermes sessions
- FTS5 search
- tool interface discovery

_Importance: 5 · Confidence: 1_
