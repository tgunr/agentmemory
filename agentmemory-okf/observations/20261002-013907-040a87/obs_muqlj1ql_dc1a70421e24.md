---
type: discovery
title: session_search tool schema for past conversation recall
description: Retrieved the schema for the session_search tool used to search or read old Hermes sessions.
resource: agentmemory://observation/obs_muqlj1ql_dc1a70421e24
tags: ["Hermes session search", "FTS5", "conversation history recall", "message scroll window", "tool schema discovery", "discovery"]
timestamp: 2026-10-02T06:42:41.418389+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 2
confidence: 1
---
# Summary

The agent retrieved the schema for session_search, a tool for searching or reading past Hermes sessions through FTS5 or message windows. The definition covers four usage shapes, filtering options, and a warning that conversation history must not override a direct user-provided source.

## Facts
- session_search recalls past conversations by searching or reading old Hermes sessions with FTS5 or scrolling inside one; results are actual database messages and no LLM processing is used.
- Discovery shape uses query for keywords, phrases, or boolean search; omitting query browses recent sessions; limit defaults to 3 with max 10; sort can be newest or oldest; detail can be adaptive or full.
- In discovery, adaptive fully hydrates the top-ranked result and returns the exact anchor message for lower-ranked results; full returns bookends and the complete anchored window for every result.
- after and before set inclusive or exclusive time bounds on session start using ISO dates/datetimes or relative durations such as 7d, 24h, or 2w.
- exclude_session_ids omits sessions already inspected this task and their lineage, capped at 20.
- Scroll shape requires session_id plus around_message_id and has optional window defaulting to 5 and clamped to 1-20; session_id alone reads a whole session; no arguments browses recent sessions.
- role_filter defaults to user,assistant for discovery; pass user,assistant,tool to include tool output or tool to search tool output only.
- profile reads another Hermes profile database in read-only mode and is used to resolve session links by splitting the profile and id segments.
- Use session_search for questions about past conversations; when the user gave a direct source such as URL, file, contact, or live system, inspect that source first.
- Never conclude not found from history alone, and when referring the user to a session write its link value verbatim inline so it renders as a titled link.

## Concepts
- Hermes session search
- FTS5
- conversation history recall
- message scroll window
- tool schema discovery

_Importance: 2 · Confidence: 1_
