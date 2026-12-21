---
type: Observation
title: Retrieved session_search tool schema (FTS5 conversation history)
description: tool_describe call returned the full argument schema for the session_search tool
resource: agentmemory://observation/obs_mxmsp58n_4f776aa0f1e6
tags: ["session_search", "FTS5", "conversation history search", "Hermes sessions", "tool schema discovery", "observation"]
timestamp: 2026-12-14T04:51:25.511943+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 2
confidence: 1
---
# Summary

A tool_describe call returned the complete schema for session_search, the tool used to search and read past Hermes conversations. The agent learned the tool's four query shapes and parameters so it can correctly decide when to use discovery, scroll, full-session read, or browse modes. This is routine tool-metadata lookup with no code or system changes.

## Facts
- session_search searches past Hermes conversations using FTS5; results are actual DB messages, no LLM involved
- Four argument shapes: query = discovery (top-N matching sessions, top result fully hydrated); session_id + around_message_id = scroll (window around anchor); session_id alone = read whole session, resolving @session:profile/id links by splitting on '/'; no args = browse recent sessions
- Discovery params: query, limit (default 3, max 10), sort (newest/oldest), detail (adaptive/full), after/before (ISO dates or relative durations like 7d/24h/2w), exclude_session_ids (cap 20)
- Scroll params: window clamped to [1,20], default 5; default role_filter 'user,assistant' since tool output is noise
- Guidance: for questions about past conversations use it; when the user gave a direct source (URL, file, contact, live system) inspect that first; never conclude 'not found' from history alone; when referring to a session write its link value verbatim inline

## Concepts
- session_search
- FTS5
- conversation history search
- Hermes sessions
- tool schema discovery

_Importance: 2 · Confidence: 1_
