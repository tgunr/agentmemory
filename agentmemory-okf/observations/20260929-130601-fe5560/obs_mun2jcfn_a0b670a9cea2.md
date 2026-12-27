---
type: CommandRun
title: server.py module binding and methods_prompt.py handler registration
description: Inspected server.py lines 3485-3515 and methods_prompt.py head via execute_code/sed
resource: agentmemory://observation/obs_mun2jcfn_a0b670a9cea2
tags: ["JSON-RPC handler binding", "method_ctx.bind_module module registration pattern", "server.py globals rebinding", "commandrun"]
timestamp: 2026-09-29T19:27:44.043223+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

The executed code revealed that server.py dynamically binds JSON-RPC handler modules at runtime by importing them under private names and calling register() on each with the server module as the target, allowing handler functions to reference server globals directly. methods_prompt.py is one such bound module containing prompt, attachment, and respond handlers, using a HandlerRegistry from method_ctx for decoration.

## Facts
- server.py imports many methods modules as private aliases (e.g., _methods_prompt, _methods_complete, _methods_tools) at lines 3485-3515
- server.py iterates over imported modules and calls _m.register(sys.modules[__name__]) to rebind each module's handlers onto server.py's globals, then deletes _m
- methods_prompt.py docstring states handler bodies are rebound onto server.py globals at install time via method_ctx.bind_module and reference server.py globals bare
- methods_prompt.py creates _registry = HandlerRegistry() from .method_ctx, exposing method = _registry.method and _profile_scoped = _registry.profile_scoped decorators
- methods_prompt.py handles Prompt/attachment/respond JSON-RPC handlers

## Concepts
- JSON-RPC handler binding
- method_ctx.bind_module module registration pattern
- server.py globals rebinding

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/method_ctx.py`

_Importance: 5 · Confidence: 1_
