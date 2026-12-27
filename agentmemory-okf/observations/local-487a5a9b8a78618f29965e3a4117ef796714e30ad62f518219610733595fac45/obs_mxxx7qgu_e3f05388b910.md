---
type: CommandRun
title: session_search tool interface described via tool_describe
description: Post-tool-call output introspecting the session_search search/scroll/read tool
resource: agentmemory://observation/obs_mxxx7qgu_e3f05388b910
tags: ["session_search tool", "conversation history search", "FTS5 full-text search", "compression lineage", "commandrun"]
timestamp: 2026-12-21T23:43:19.230120+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 5
confidence: 1
---
# Summary

The agent introspected the session_search tool to understand its API surface. The tool enables discovery, scrolling, lineage search, full session reads, and browsing of Hermes conversation history via FTS5, returning raw database messages without LLM processing.

## Facts
- Tool name: session_search, invoked through tool_describe with names=["session_search"]
- Five invocation shapes: query discovery; session_id + around_message_id scroll; query + session_id lineage search; session_id alone full read; no-args browse recent
- Parameters: query, limit (max 10), sort (newest/oldest), detail (adaptive/full), after, before, exclude_session_ids (max 20), session_id, around_message_id, window
- Resolution rule: session_id links split on '/' into profile + id; results are raw DB messages, no LLM involvement
- Status: ok, duration 1063ms, no error; output truncated after window parameter description

## Concepts
- session_search tool
- conversation history search
- FTS5 full-text search
- compression lineage

## Files
- `tool_describe output`

_Importance: 5 · Confidence: 1_
