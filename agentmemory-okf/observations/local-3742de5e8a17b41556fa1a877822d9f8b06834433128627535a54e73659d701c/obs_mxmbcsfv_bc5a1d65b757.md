---
type: discovery
title: Tool Description: session_search
description: Exploring capabilities of the conversation history search tool
resource: agentmemory://observation/obs_mxmbcsfv_bc5a1d65b757
tags: ["FTS5", "conversation history search", "session lineage", "discovery shape", "scroll shape", "discovery"]
timestamp: 2026-12-13T20:45:55.579285+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 3
confidence: 1
---
# Summary

The agent queried the description of the 'session_search' tool to understand how to retrieve and navigate past conversation histories. This tool is critical for maintaining continuity and performing exploratory recall of previous tasks.

## Facts
- session_search uses FTS5 for searching past Hermes conversations.
- Supports five "shapes": discovery (top-N matching), scroll (window around anchor), search inside session, read whole session, and browse recent.
- Parameters include query, limit, sort (newest/oldest), detail (adaptive/full), and time bounds (after/before).
- Can filter out already inspected sessions using exclude_session_ids.

## Concepts
- FTS5
- conversation history search
- session lineage
- discovery shape
- scroll shape

_Importance: 3 · Confidence: 1_
