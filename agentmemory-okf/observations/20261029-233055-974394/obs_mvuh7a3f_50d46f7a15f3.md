---
type: FileRead
title: Read tui_gateway server.py and sessions contract module
description: Inspecting JSON-RPC dispatch helpers and session contract definitions
resource: agentmemory://observation/obs_mvuh7a3f_50d46f7a15f3
tags: ["JSON-RPC dispatch", "session steering authority", "transport fanout", "contract generation", "fileread"]
timestamp: 2026-10-30T04:32:20.952988+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

Inspected the TUI gateway's core dispatch and session authority logic alongside the session lifecycle contract module. The authority check deliberately uses transport membership rather than slot identity so mirrored/fanout clients retain steering rights. These files are central to JSON-RPC method registration and session security invariants.

## Facts
- server.py defines _ok/_err JSON-RPC response helpers and register_method/method decorator registration seam
- _normalize_request validates JSON-RPC requests (method non-empty string, params object)
- _current_session_steer_authority verifies unforgeable steering authority via ContextVar-bound transport membership in live session slot, supporting fanout/mirrored transports
- contracts/sessions.py declares session lifecycle contracts (create/resume/activate/close, history, compression, undo, listing, spawn-tree, replay, stateless LLM call)
- register_method and generated contract tests enforce that every registered method has a contract

## Concepts
- JSON-RPC dispatch
- session steering authority
- transport fanout
- contract generation

## Files
- `tui_gateway/server.py`
- `tui_gateway/contracts/sessions.py`

_Importance: 5 · Confidence: 1_
