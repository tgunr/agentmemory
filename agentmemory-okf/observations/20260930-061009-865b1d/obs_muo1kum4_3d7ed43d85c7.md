---
type: Search
title: Tool search for session_search returned 5 session-related tools
description: Post-tool-call observation from tool_search with query "session_search"
resource: agentmemory://observation/obs_muo1kum4_3d7ed43d85c7
tags: ["session search", "Hermes sessions", "FTS5", "agent memory", "mcp-agentmemory", "search"]
timestamp: 2026-09-30T11:48:40.827196+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

A tool_search for "session_search" discovered the session_search plugin and four related MCP agent-memory/desktop-commander tools. The session_search tool enables reading and scrolling through Hermes session history stored in an FTS5 database, while the agent memory tools provide recall of past observations, session listings, and git commit-to-session lookups. This establishes the available tooling for retrieving historical conversation context.

## Facts
- tool_search returned 263 total available tools; query "session_search" matched 5 tools
- session_search is a plugin source tool that recalls past Hermes sessions using FTS5 full-text search
- session_search supports four shapes: query (discovery), session_id + around_message_id (scroll), session_id alone (read whole session), no args (browse recent)
- session_search results are actual DB messages, no LLM involved
- mcp__agentmemory__memory_recall requires a "query" arg to search past session observations
- mcp__agentmemory__memory_commit_lookup requires a "sha" arg to look up sessions that produced a git commit
- mcp__desktop_commander__list_sessions lists active terminal sessions with PID, blocked status, and runtime

## Concepts
- session search
- Hermes sessions
- FTS5
- agent memory
- mcp-agentmemory

_Importance: 3 · Confidence: 1_
