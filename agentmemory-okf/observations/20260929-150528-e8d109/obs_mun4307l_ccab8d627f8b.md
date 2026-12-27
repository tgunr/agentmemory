---
type: discovery
title: Described session_search tool capabilities
description: Introspection of Hermes conversation history search tool
resource: agentmemory://observation/obs_mun4307l_ccab8d627f8b
tags: ["Hermes session search", "FTS5 conversation history", "tool introspection", "discovery"]
timestamp: 2026-09-29T20:11:00.943871+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

The agent invoked tool_describe on session_search to learn its API. The tool provides FTS5-backed search of Hermes conversation history with discovery, scroll, read, and browse shapes, returning real database messages without LLM involvement. It is intended for questions about past conversations, while direct sources (URLs, files, contacts, live systems) should be inspected first.

## Facts
- session_search has four shapes: query (discovery), session_id + around_message_id (scroll), session_id alone (read whole session), no args (browse recent)
- Discovery shape supports limit (default 3, max 10), sort (newest/oldest), detail (adaptive/full), after/before time bounds, exclude_session_ids (cap 20)
- Scroll shape supports window (clamped 1-20, default 5) and optional role_filter
- profile parameter reads another Hermes profile's database read-only; @session:<profile>/<id> links resolve by splitting on '/'
- Results are actual DB messages with no LLM; searches conversation history only, never live sources

## Concepts
- Hermes session search
- FTS5 conversation history
- tool introspection

_Importance: 3 · Confidence: 1_
