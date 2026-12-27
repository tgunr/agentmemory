---
type: CommandRun
title: Inspected JSON-RPC handler helpers in Hermes agent
description: Verified _ok/_err return dicts and methods_prompt.py structure
resource: agentmemory://observation/obs_mun41ioe_dcf6a9e5ff13
tags: ["JSON-RPC 2.0 response envelope", "method registration seam", "handler module binding", "commandrun"]
timestamp: 2026-09-29T20:09:51.563974+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Confirmed the JSON-RPC response envelope helpers (_ok/_err) in server.py and the docstring/header of methods_prompt.py, which holds prompt/attachment/respond handlers that get bound into server.py globals at install time. This establishes the response format contract used by TUI gateway methods.

## Facts
- Executed Python via execute_code to read /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py head (80 lines)
- Grep located def _ok at server.py line 844 returning {"jsonrpc": "2.0", "id": rid, "result": result}
- Grep located def _err at server.py line 848 returning {"jsonrpc": "2.0", "id": rid, "error": {"code": code, "message": msg, ...data}}
- methods_prompt.py bodies are rebound onto server.py globals at install time via method_ctx.bind_module
- register_method is the single registration seam for method names

## Concepts
- JSON-RPC 2.0 response envelope
- method registration seam
- handler module binding

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 5 · Confidence: 1_
