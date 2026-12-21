---
type: discovery
title: session_search tool interface described
description: tool_describe returned the full parameter schema for session_search
resource: agentmemory://observation/obs_muo0b16d_1ac6038c0dcc
tags: ["Hermes sessions", "FTS5 search", "session_search", "@session link resolution", "conversation history search", "discovery"]
timestamp: 2026-09-30T11:13:03.156114+00:00
source: agentmemory
session_id: 20260930_061238_e12ce3
importance: 4
confidence: 1
---
# Summary

A tool_describe call retrieved the complete schema for session_search, Hermes' FTS5-based conversation history search tool. The description covers discovery, scroll, read, and browse modes, along with parameter defaults and constraints such as link verbatim rendering and time-bound filtering. This matters because agents use session_search to recall past work and resolve @session links without relying on LLM memory.

## Facts
- session_search provides four shapes: query (discovery), session_id + around_message_id (scroll), session_id alone (read whole session), and no args (browse recent)
- It uses FTS5 full-text search over actual DB messages, not LLM-generated results, and searches conversation history only
- @session:<profile>/<id> links resolve by splitting on '/' into profile and id segments; the link value is written verbatim inline
- Key parameters include query, limit (default 3, max 10), sort (newest/oldest), detail (adaptive/full), after/before time bounds, exclude_session_ids (cap 20), window (clamped [1,20], default 5), role_filter, and profile

## Concepts
- Hermes sessions
- FTS5 search
- session_search
- @session link resolution
- conversation history search

_Importance: 4 · Confidence: 1_
