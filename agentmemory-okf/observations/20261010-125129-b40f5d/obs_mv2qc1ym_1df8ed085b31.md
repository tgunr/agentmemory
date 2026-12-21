---
type: Search
title: Discovered session_search tool via tool_search
description: Searched for "session_search" and found 3 matching tools
resource: agentmemory://observation/obs_mv2qc1ym_1df8ed085b31
tags: ["session_search", "FTS5 full-text search", "Hermes sessions", "conversation history retrieval", "search"]
timestamp: 2026-10-10T18:30:27.307146+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

The agent searched for available tools matching "session_search" and discovered three tools. The primary match, session_search, is a plugin-based tool enabling FTS5 search and scrolling through past Hermes conversation sessions, supporting discovery, anchored scrolling, full session reads, and recent session browsing using actual database messages.

## Facts
- tool_search returned 3 matches for query "session_search": session_search, mcp__redmine__search, mcp__docmost__search
- session_search is a plugin tool for recalling past Hermes sessions using FTS5 full-text search
- session_search supports four shapes: query (discovery), session_id + around_message_id (scroll), session_id alone (read whole session), no args (browse recent)
- session_search results are actual DB messages with no LLM processing

## Concepts
- session_search
- FTS5 full-text search
- Hermes sessions
- conversation history retrieval

## Files
- `tool_search`

_Importance: 4 · Confidence: 1_
