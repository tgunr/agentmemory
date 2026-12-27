---
type: CommandRun
title: Describe session_search tool schema
description: FTS5 Hermes conversation search tool introspection via tool_describe
resource: agentmemory://observation/obs_mxyjqkuj_58b70bfa07f7
tags: ["FTS5 full-text search", "Hermes conversation search", "tool schema introspection", "compression lineage", "commandrun"]
timestamp: 2026-12-22T10:13:49.963505+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 3
confidence: 1
---
# Summary

The agent ran tool_describe on session_search to retrieve its full parameter schema and behavioral contract. The tool enables full-text search over conversation history with five access patterns for discovery, scrolling, lineage search, whole-session reads, and browsing. Results are raw database messages and the documentation explicitly cautions against treating history search as exhaustive when a direct source (URL, file, contact, live system) was provided.

## Facts
- tool_describe was called with names: ["session_search"]
- session_search uses FTS5 to search or read past Hermes conversations
- Five shapes: query (discovery), session_id + around_message_id (scroll), query + session_id (lineage search), session_id alone (read whole), no args (browse recent)
- Parameters: query, limit (max 10), sort (newest/oldest), detail (adaptive/full), after, before, exclude_session_ids (max 20), session_id, around_message_id, window
- Results are actual DB messages, not LLM output; tool warns not to conclude "not found" from history alone when a direct source exists
- Call status: ok, duration_ms: 1059, task_id: api-60cb742706742e28

## Concepts
- FTS5 full-text search
- Hermes conversation search
- tool schema introspection
- compression lineage

_Importance: 3 · Confidence: 1_
