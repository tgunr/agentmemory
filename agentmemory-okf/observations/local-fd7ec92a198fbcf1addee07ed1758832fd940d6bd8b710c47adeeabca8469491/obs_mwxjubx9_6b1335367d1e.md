---
type: discovery
title: session_search tool schema returned by tool_describe
description: Hermes conversation history search interface
resource: agentmemory://observation/obs_mwxjubx9_6b1335367d1e
tags: ["session_search", "Hermes conversation search", "FTS5 full-text search", "discovery"]
timestamp: 2026-11-26T12:49:16.509498+00:00
source: agentmemory
session_id: local-fd7ec92a198fbcf1addee07ed1758832fd940d6bd8b710c47adeeabca8469491
importance: 2
confidence: 1
---
# Summary

A tool_describe call returned the full parameter schema for session_search, the Hermes conversation search tool backed by FTS5. It enables discovery by keyword query, scrolling around an anchor message, reading entire sessions by ID, and browsing recent sessions, with optional time bounds and role filtering. This matters because past conversations should be inspected via history before concluding information is unavailable.

## Facts
- tool_describe was called with names=["session_search"] and returned ok status in 430ms
- session_search supports four shapes: query (discovery), session_id + around_message_id (scroll), session_id alone (read whole session), and no args (browse recent)
- Discovery defaults: limit 3 (max 10), browse/no-args default 10; detail modes are adaptive (default) and full
- Scroll window clamped to [1, 20], default 5; after/before accept ISO date/datetime or relative durations (7d, 24h, 2w)
- exclude_session_ids caps at 20 and omits inspected sessions and their lineage
- Results are actual DB messages, no LLM; searches conversation history only

## Concepts
- session_search
- Hermes conversation search
- FTS5 full-text search

_Importance: 2 · Confidence: 1_
