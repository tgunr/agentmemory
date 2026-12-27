---
type: discovery
title: Inspected method registration/global binding and event payload contracts
description: Inspected methods_prompt.py, server.py, and contracts/events.py in the Hermes TUI gateway to understand handler binding and payload schemas.
resource: agentmemory://observation/obs_mun2rypy_52a5bac33ec5
tags: ["method registration pattern", "module globals binding", "JSON-RPC handlers", "event payload contracts", "TUI gateway", "discovery"]
timestamp: 2026-09-29T19:34:26.181664+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

The inspection revealed the TUI gateway's method registration architecture: per-module handlers bind to the server's globals through a shared HandlerRegistry and bind_module helper rather than importing server state directly. It also captured the MessageCompletePayload schema, which is relevant to understanding turn completion/event emission contracts.

## Facts
- methods_prompt.py docstring states handler bodies are rebound onto server.py globals at install time via method_ctx.bind_module, so they reference server.py globals bare.
- methods_prompt.py imports HandlerRegistry and bind_module from .method_ctx and creates _registry = HandlerRegistry(), with method = _registry.method and _profile_scoped = _registry.profile_scoped.
- methods_prompt.py defines register(server) at line 1267 that calls bind_module(globals(), server, skip=("_",)).
- server.py imports methods_profiles as _methods_profiles, methods_prompt as _methods_prompt, and methods_session as _methods_session (around line 3492/3506) to install the method modules.
- MessageCompletePayload is defined at line 183 of contracts/events.py with fields: text, usage, status, reasoning, warning, response_previewed, response_transformed, billing, failure_reason, rendered, error, recoverable, error_surface, partial.
- The docstring of MessageCompletePayload notes producers include prompt_turn._complete_turn_payload, session_auto_continue._emit_terminal_turn_error, agent_callbacks._mirror_subagent_to_child, and compute_host_bridge.
- The execution emitted SyntaxWarnings about invalid escape sequences in the grep pattern string (exit code 0, harmless).

## Concepts
- method registration pattern
- module globals binding
- JSON-RPC handlers
- event payload contracts
- TUI gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`

_Importance: 4 · Confidence: 1_
