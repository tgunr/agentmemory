---
type: FileRead
title: Read methods_tools.py JSON-RPC handlers split from server.py
description: tui_gateway module hosting verbatim-moved handlers rebound via method_ctx.py
resource: agentmemory://observation/obs_mt34jfgu_b60bf181f759
tags: ["JSON-RPC handlers", "method registry / HandlerRegistry", "server.py refactor split", "verbatim code move", "fileread"]
timestamp: 2026-08-21T15:48:41.352150+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

Read the head of methods_tools.py, which hosts JSON-RPC handlers moved verbatim from server.py during a refactor split. The handlers are rebound onto server.py's globals at install time through method_ctx.py's HandlerRegistry. Only the first 15 lines were returned; the file continues to line 2574.

## Facts
- Path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- File size: 100577 bytes, 2574 total lines; output truncated after line 15
- Contains JSON-RPC handlers for tools/system/slash.exec/insights/rollback/browser-plugins-cron-skills, moved verbatim from server.py
- Handler bodies are byte-identical to pre-split server.py form; rebound onto server.py globals at install time via method_ctx.py
- Instantiates HandlerRegistry from .method_ctx; exposes method and _profile_scoped decorators
- First registered handler shown: system.battery at line 14

## Concepts
- JSON-RPC handlers
- method registry / HandlerRegistry
- server.py refactor split
- verbatim code move

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
