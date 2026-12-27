---
type: FileRead
title: Read method_ctx.py HandlerRegistry seam
description: Deferred @method registrar for tui_gateway methods_* split
resource: agentmemory://observation/obs_mtf2kb9f_1f4448ecc423
tags: ["HandlerRegistry", "JSON-RPC handler split", "deferred registration", "__globals__ rebinding", "method decorator", "profile_scoped", "fileread"]
timestamp: 2026-08-30T00:26:37.439092+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 8
confidence: 1
---
# Summary

Read the first 45 of 53 lines of method_ctx.py, which implements the mechanical-move seam for splitting server.py's JSON-RPC handlers into methods_* modules. HandlerRegistry defers @method registration and rebinding handler __globals__ to server.py's namespace at install time, preserving byte-identical handler bodies. File truncated at line 45; remainder (install loop tail) not captured.

## Facts
- File /Users/davec/.hermes/hermes-agent/tui_gateway/method_ctx.py defines HandlerRegistry class
- HandlerRegistry.__init__ initializes _pending as list of (name, FunctionType) tuples
- method(name) decorator defers registration by appending (name, fn) to _pending and returning fn unchanged
- profile_scoped(fn) marks fn._hermes_profile_scoped = True for later application at install
- install(server) rebinding pending handlers onto server globals via types.FunctionType using vars(server)
- Purpose: move ~130 JSON-RPC handlers out of 19K-line server.py without rewriting bodies; global X statements keep mutating server.py state
- No import cycle: methods_* modules never import server at module level; server imports them and passes itself to register()

## Concepts
- HandlerRegistry
- JSON-RPC handler split
- deferred registration
- __globals__ rebinding
- method decorator
- profile_scoped

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/method_ctx.py`

_Importance: 8 · Confidence: 1_
