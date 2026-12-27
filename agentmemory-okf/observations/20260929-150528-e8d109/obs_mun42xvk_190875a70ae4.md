---
type: CommandRun
title: Session search tool discovery
description: Tool search returned session_search and mcp__agentmemory__memory_recall for retrieving past conversations
resource: agentmemory://observation/obs_mun42xvk_190875a70ae4
tags: ["session search", "FTS5", "past conversation recall", "mcp-agentmemory", "commandrun"]
timestamp: 2026-09-29T20:10:57.919033+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

A tool_search for "session search past conversations" returned two relevant tools: session_search for browsing and searching Hermes sessions via FTS5 without LLM involvement, and mcp__agentmemory__memory_recall for recalling past session observations. These tools enable retrieval of historical conversation context and past decisions from previous sessions.

## Facts
- session_search plugin tool discovered for FTS5-based Hermes session search and scroll
- session_search supports four modes: query discovery, session_id + around_message_id scroll, session_id alone read, or no-args browse
- mcp__agentmemory__memory_recall MCP tool discovered for recalling past session observations and decisions
- mcp__agentmemory__memory_recall requires a query parameter

## Concepts
- session search
- FTS5
- past conversation recall
- mcp-agentmemory

_Importance: 4 · Confidence: 1_
