---
type: discovery
title: session_search tool schema described
description: post_tool_call hook returned full parameter and behavior spec for session_search
resource: agentmemory://observation/obs_mu73a8yj_949a85db0eb1
tags: ["session_search", "Hermes FTS5 conversation history", "session link resolution", "discovery"]
timestamp: 2026-09-18T15:04:20.440213+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 4
confidence: 1
---
# Summary

The tool_describe hook returned the complete schema and behavioral description for session_search, an FTS5-backed Hermes tool for recalling past conversations. It supports discovery queries, scrolling around an anchor message, reading whole sessions to resolve session links, and browsing recent sessions, with optional time bounds and role filtering.

## Facts
- session_search has four shapes selected by args: query (discovery), session_id + around_message_id (scroll), session_id alone (read whole session), no args (browse recent)
- It searches Hermes conversation history via FTS5 and returns actual DB messages, not LLM output
- Resolves session links of the form @session:profile/id by splitting on / into profile and id segments
- Discovery defaults: limit 3 (max 10), sort relevance-only, detail adaptive, role_filter user,assistant
- Time bounds after (inclusive) and before (exclusive) accept ISO dates or relative durations like 7d, 24h, 2w
- exclude_session_ids caps at 20; scroll window clamps to [1, 20] with default 5

## Concepts
- session_search
- Hermes FTS5 conversation history
- session link resolution

_Importance: 4 · Confidence: 1_
