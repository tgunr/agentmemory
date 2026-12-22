---
type: Search
title: session_search tool discovered via tool_search
description: FTS5-based Hermes conversation search plugin among 311 available tools
resource: agentmemory://observation/obs_mxxx7nvv_168e8dea7332
tags: ["full-text search (FTS5)", "Hermes conversation search", "tool discovery", "session_search", "search"]
timestamp: 2026-12-21T23:43:15.883915+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

A tool_search for "session_search" successfully located the session_search plugin tool, which enables full-text search and scrolling through past Hermes conversations. The result also revealed four additional search-related tools across connectors, mcp-agentmemory, and mcp-comfyui sources, expanding the available discovery surface for conversation, meeting, image, commit, and bisect operations.

## Facts
- tool_search executed with query "session_search" returned 311 total available tools
- session_search is a plugin source for searching or reading past Hermes conversations using FTS5
- session_search supports five shapes: query-based discovery, scroll around message ID, query within session lineage, read whole session
- Four sibling tools also surfaced: connectors__granola_mcp__SEARCH_MEETINGS, mcp__agentmemory__memory_vision_search, mcp__agentmemory__memory_commit_lookup, mcp__comfyui__bisect_reset
- session_search requires no required arguments

## Concepts
- full-text search (FTS5)
- Hermes conversation search
- tool discovery
- session_search

## Files
- `tool_search`

_Importance: 3 · Confidence: 1_
