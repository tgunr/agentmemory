---
type: FileRead
title: Read method_ctx.py handler rebinding module
description: execute_code cat/grep of Hermes agent tui_gateway module
resource: agentmemory://observation/obs_mun3vrln_700ada8c41c5
tags: ["types.FunctionType rebinding", "deferred decorator registry", "module globals binding seam", "closure cell rebinding", "fileread"]
timestamp: 2026-09-29T20:05:23.189503+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 6
confidence: 1
---
# Summary

The agent inspected method_ctx.py to understand how split modules register JSON-RPC handlers onto server.py. The module uses a rebind mechanism that recreates functions with server.py's module globals so global mutations stay consistent, plus a deferred HandlerRegistry for @method decorators. This is the core mechanism allowing handler code to live in separate files while mutating server.py state.

## Facts
- Path: /Users/davec/.hermes/hermes-agent/tui_gateway/method_ctx.py
- module acts as a seam for server.py handler/helper split; server.py calls bind_module after all globals exist
- rebind() copies functions via types.FunctionType against server.py namespace, rebinding same-module closure cells recursively
- HandlerRegistry defers @method registration; install() rebinds pending handlers and calls server.register_method
- bind_module publishes module globals onto server, rebinding functions, class methods, and dispatch tables; skips imports, dunders, and _PLUMBING names
- contextlib.contextmanager wrapper generators are unwound via __wrapped__ and re-wrapped so server globals are visible

## Concepts
- types.FunctionType rebinding
- deferred decorator registry
- module globals binding seam
- closure cell rebinding

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/method_ctx.py`

_Importance: 6 · Confidence: 1_
