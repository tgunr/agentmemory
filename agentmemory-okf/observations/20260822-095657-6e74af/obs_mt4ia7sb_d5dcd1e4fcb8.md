---
type: FileRead
title: Read methods_tools.py command handlers (lines 700-784)
description: tui_gateway/methods_tools.py showing focus, retry, and steer command logic
resource: agentmemory://observation/obs_mt4ia7sb_d5dcd1e4fcb8
tags: ["command handler", "session history management", "context compression", "user-originated turn detection", "history truncation and versioning", "fileread"]
timestamp: 2026-08-22T15:01:12.295589+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

Read a section of methods_tools.py containing command handlers for focus toggle, retry, and steer. The retry logic is notable for filtering out non-user-originated timeline markers using is_user_originated_turn before truncating session history and re-sending the last user message, addressing issue #80622.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Lines 700-720: focus toggle calls config.set with key "focus" value "on"/"off", returns exec type using format_focus_toggle_message
- Lines 722-764: /retry handler validates session and running state, error codes 4001/4009/4018
- /retry walks history backwards using is_user_originated_turn from agent.context_compressor to skip timeline bookkeeping and compaction handoff markers
- /retry truncates session["history"] to history[:last_user_idx] under history_lock and increments history_version
- /retry returns _ok with type "send" and the recovered user message content
- Lines 766-784: /steer handler delegates to agent.steer(arg) or falls back to send type, error code 4004 for missing arg
- Comment references issue #80622 regarding /retry re-sending opaque markers and truncation

## Concepts
- command handler
- session history management
- context compression
- user-originated turn detection
- history truncation and versioning

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
