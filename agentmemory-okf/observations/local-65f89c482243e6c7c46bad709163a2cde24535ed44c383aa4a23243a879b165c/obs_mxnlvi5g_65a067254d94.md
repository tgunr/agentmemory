---
type: discovery
title: Tool Description: session_search
description: Details of the session_search capability for historical retrieval
resource: agentmemory://observation/obs_mxnlvi5g_65a067254d94
tags: ["FTS5", "session discovery", "context retrieval", "compression lineage", "discovery"]
timestamp: 2026-12-14T18:28:11.044335+00:00
source: agentmemory
session_id: local-65f89c482243e6c7c46bad709163a2cde24535ed44c383aa4a23243a879b165c
importance: 3
confidence: 1
---
# Summary

The agent inspected the documentation for the `session_search` tool. This tool is critical for retrieving context from previous conversations via FTS5-powered discovery, scrolling, and targeted searching.

## Facts
- session_search uses FTS5 to search past Hermes conversations.
- Supports five shapes: discovery (query), scroll (session_id + around_message_id), search inside session (query + session_id), read whole session (session_id), and browse (no args).
- Discovery shape parameters include query, limit, sort (newest/oldest), detail (adaptive/full), after, and before.
- When referring to sessions, the `link` value must be written verbatim inline.

## Concepts
- FTS5
- session discovery
- context retrieval
- compression lineage

_Importance: 3 · Confidence: 1_
