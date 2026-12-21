---
type: Observation
title: session_search tool description retrieved
description: Tool schema for searching past Hermes conversations via FTS5
resource: agentmemory://observation/obs_mvulylty_a1563db5f728
tags: ["session_search", "FTS5", "conversation history search", "Hermes profiles", "message anchoring and scrolling", "observation"]
timestamp: 2026-10-30T06:45:34.336846+00:00
source: agentmemory
session_id: 20261030_014458_fc51f2
importance: 2
confidence: 1
---
# Summary

A tool_describe call retrieved the schema for session_search, the tool used to recall past conversations or scroll within a session. This matters because it defines how to resolve @session links, choose discovery vs. scroll vs. browse modes, and avoid wrongly concluding a topic was never discussed based only on history.

## Facts
- session_search searches past Hermes conversations using FTS5 or scrolls inside a session; results are actual DB messages, no LLM.
- Four shapes: query = discovery (top-N sessions, top result fully hydrated); session_id + around_message_id = scroll window around an anchor; session_id alone = read whole session (resolves @session:<profile>/<id> links by splitting on '/'); no args = browse recent sessions.
- When the user gave a direct source (URL, file, contact, live system), inspect it first; never conclude 'not found' from history alone. When referring the user to a session, write its link value verbatim inline.
- Parameters: query, limit (default 3, max 10; bump to 5-10 for multi-session topics), sort (newest/oldest), detail (adaptive default or full), after/before (ISO or relative like 7d/24h/2w), exclude_session_ids (cap 20), session_id, around_message_id, window (clamped 1-20, default 5), role_filter (default 'user,assistant'; use 'user,assistant,tool' or 'tool'), profile for read-only cross-profile sessions.
- exclude_session_ids omits already-inspected sessions and their lineage so a later query explores instead of repeating the same hit.

## Concepts
- session_search
- FTS5
- conversation history search
- Hermes profiles
- message anchoring and scrolling

_Importance: 2 · Confidence: 1_
