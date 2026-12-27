---
type: FileRead
title: Read methods_tools.py JSON-RPC handler module
description: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mt39o3u1_a67aac241ff9
tags: ["JSON-RPC handlers", "HandlerRegistry", "method rebinding", "quick command argument substitution", "code module split", "fileread"]
timestamp: 2026-08-21T18:12:17.638192+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

Read the first 20 lines of methods_tools.py, which hosts JSON-RPC handlers split out of server.py. The handlers remain byte-identical to their originals and are rebound onto server.py's globals at install time, indicating a code refactoring that preserves runtime behavior while reorganizing module structure.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- File size: 101056 bytes, 2588 total lines; read was truncated at line 20
- Module contains JSON-RPC / slash.exec / insights / rollback / browser-plugins-cron-skills handlers moved verbatim from server.py
- Handler bodies are byte-identical to pre-split server.py form; rebound onto server.py globals at install time via method_ctx.py
- Uses HandlerRegistry from .method_ctx; exposes method and _profile_scoped decorators
- _substitute_quick_command_args(cmd, arg) replaces $1/$@ with shell-quoted arg for command.dispatch and _handle_message quick_commands exec paths

## Concepts
- JSON-RPC handlers
- HandlerRegistry
- method rebinding
- quick command argument substitution
- code module split

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
