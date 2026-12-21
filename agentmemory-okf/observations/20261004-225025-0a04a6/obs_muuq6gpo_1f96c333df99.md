---
type: Observation
title: Described session_search for recalling past sessions
description: Tool metadata for Hermes session_search with FTS5 history search and read-only profile access.
resource: agentmemory://observation/obs_muuq6gpo_1f96c333df99
tags: ["session_search", "past conversation recall", "FTS5", "Hermes session history", "message scrolling", "read-only profile access", "observation"]
timestamp: 2026-10-05T04:03:57.081427+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 3
confidence: 1
---
# Summary

The tool description clarified how to use session_search for recalling prior Hermes conversations and navigating session history. It emphasizes direct-source inspection before history searches and exact link handling when pointing users back to a session.

## Facts
- session_search recalls past conversations by searching or reading old Hermes sessions with FTS5, or scrolling inside one.
- It has four input shapes: query for discovery; session_id plus around_message_id for scrolling a window around an anchor; session_id alone to read a whole session; no args to browse recent sessions.
- Discovery returns top-N matching sessions and fully hydrates the top result; lower-ranked results return only the exact anchor message under adaptive detail, while full returns bookends and complete anchored windows.
- Results are actual database messages with no LLM processing.
- It searches conversation history only; when the user gave a direct source such as a URL, file, contact, or live system, inspect that first and never conclude not found from history alone.
- When referring the user to a session, write its link value verbatim inline so it renders as a titled link.
- Discovery params include query, limit default 3 max 10, sort newest or oldest for temporal bias, detail adaptive or full, after and before time bounds, and exclude_session_ids capped at 20.
- Scroll params require session_id and around_message_id; window is clamped to 1-20 and defaults to 5; the anchor should use match_message_id from a discovery result or any id from a prior window.
- role_filter accepts comma-separated roles and defaults to user,assistant; pass user,assistant,tool to include tool output or tool to search tool output only.
- profile optionally reads sessions from another Hermes profile database read-only; use it when resolving an @session profile/id link by splitting the profile and id segments.

## Concepts
- session_search
- past conversation recall
- FTS5
- Hermes session history
- message scrolling
- read-only profile access

_Importance: 3 · Confidence: 1_
