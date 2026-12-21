---
type: CommandRun
title: Described session_search tool schema via tool_describe
description: tool_describe called with names ["session_search"]
resource: agentmemory://observation/obs_mxudxevt_3aae2ebce27e
tags: ["tool schema introspection", "FTS5 full-text search", "Hermes conversation history", "session_search", "commandrun"]
timestamp: 2026-12-19T12:20:06.425897+00:00
source: agentmemory
session_id: local-68965a40e94fda081df73366856348ebf067ca72d4110c80764ac90a072ea0b6
importance: 3
confidence: 1
---
# Summary

The agent inspected the session_search tool by calling tool_describe with names ["session_search"]. The call succeeded in 4322ms and returned the full tool schema, revealing session_search is an FTS5-powered conversation history search tool with five query shapes for discovery, scrolling, lineage search, whole-session reads, and recent browsing.

## Facts
- tool_describe invoked with input {"names": ["session_search"]}
- Call status: ok, is_error: false, duration_ms: 4322
- task_id: e28a41a2-b575-40e2-8f9c-138bab6b3110
- tool_call_id: call_6f0c44215ff5374864c6ab38
- session_search uses FTS5 full-text search on Hermes conversation history only
- Five query shapes: query discovery, session_id+around_message_id scroll, query+session_id lineage search, session_id alone read whole, no args browse recent
- Results are actual DB messages, no LLM; never conclude "not found" from history alone when user gave a direct source

## Concepts
- tool schema introspection
- FTS5 full-text search
- Hermes conversation history
- session_search

_Importance: 3 · Confidence: 1_
