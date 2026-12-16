---
type: discovery
title: Tool Description: session_search
description: Capabilities and parameters of the session search tool
resource: agentmemory://observation/obs_mxm9qdv7_d304ebe4fd54
tags: ["FTS5", "session management", "conversation history search", "compression lineage", "discovery"]
timestamp: 2026-12-13T20:00:30.643257+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 3
confidence: 1
---
# Summary

The agent retrieved the technical specification for the `session_search` tool. This tool is essential for navigating, searching, and reading historical conversation data within the Hermes system.

## Facts
- session_search uses FTS5 for searching past Hermes conversations.
- Tool supports five modes: discovery (query), scroll (session_id + around_message_id), search inside session (query + session_id), read whole session (session_id alone), and browse (no args).
- Discovery mode parameters include query, limit, sort (newest/oldest), detail (adaptive/full), after, and before.
- 'adaptive' detail hydrates the top result fully; 'full' returns complete windows for all results.

## Concepts
- FTS5
- session management
- conversation history search
- compression lineage

_Importance: 3 · Confidence: 1_
