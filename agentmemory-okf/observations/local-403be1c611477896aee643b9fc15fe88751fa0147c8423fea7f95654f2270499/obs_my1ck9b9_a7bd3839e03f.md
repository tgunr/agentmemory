---
type: Search
title: Tool search for process_manage wait session
description: Post-tool-call hook output from tool_search with query "process_manage wait session"
resource: agentmemory://observation/obs_my1ck9b9_a7bd3839e03f
tags: ["tool_search", "process_manage", "session management", "connector tools", "search"]
timestamp: 2026-12-24T09:16:16.293202+00:00
source: agentmemory
session_id: local-403be1c611477896aee643b9fc15fe88751fa0147c8423fea7f95654f2270499
importance: 4
confidence: 1
---
# Summary

A tool_search was performed for "process_manage wait session" and returned 5 matches across terminal process management, Box upload session connectors, Higgsfield MCP job waiting, and ComfyUI restart. The strongest match, process_manage, is a terminal plugin tool for polling, waiting on, and killing background processes with session-based result retrieval lasting up to 7 days.

## Facts
- Search query: "process_manage wait session"
- Total available tools: 308; 5 matches returned (4 strong tier, 1 partial tier)
- process_manage (plugin, source_name: terminal) — manages terminal background processes; actions: poll, log, wait, write, submit, close, kill, handoff; results retrievable by session_id up to 7 days
- connectors__box__COMMIT_UPLOAD_SESSION and connectors__box__GET_UPLOAD_SESSION — Box chunked upload session management
- connectors__higgsfield_mcp__JOBS_WAIT — long-polls up to 12 generation jobs to terminal state
- mcp__comfyui__restart_comfyui — partial match missing "manage" and "session"

## Concepts
- tool_search
- process_manage
- session management
- connector tools

## Files
- `process_manage`
- `connectors__box__COMMIT_UPLOAD_SESSION`
- `connectors__box__GET_UPLOAD_SESSION`
- `connectors__higgsfield_mcp__JOBS_WAIT`
- `mcp__comfyui__restart_comfyui`

_Importance: 4 · Confidence: 1_
