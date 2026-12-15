---
type: discovery
title: Tool Description: session_search
description: Retrieving capabilities for searching and reading past conversations
resource: agentmemory://observation/obs_mxnooqx6_e3b2056ee289
tags: ["FTS5", "conversation history search", "session discovery", "context retrieval", "discovery"]
timestamp: 2026-12-14T19:46:54.666516+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The agent inspected the documentation for the session_search tool. This tool is critical for retrieving context from previous conversations, allowing the agent to recall past decisions, progress, or specific information discussed in prior sessions.

## Facts
- session_search uses FTS5 for searching past Hermes conversations.
- Supports five modes: discovery (query), scroll (session_id + around_message_id), search inside session (query + session_id), read whole session (session_id only), and browse (no args).
- Discovery mode supports 'limit', 'sort' (newest/oldest), 'detail' (adaptive/full), and time bounds ('after'/'before').
- Adaptive detail mode hydrates only the top-ranked result fully.

## Concepts
- FTS5
- conversation history search
- session discovery
- context retrieval

_Importance: 5 · Confidence: 1_
