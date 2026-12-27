---
type: FileRead
title: Read methods_prompt.py JSON-RPC handlers header
description: First 6 lines of 1274-line file at /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
resource: agentmemory://observation/obs_muokh10t_61c2537ad61b
tags: ["JSON-RPC handlers", "method_ctx.bind_module", "Python module globals rebinding", "fileread"]
timestamp: 2026-09-30T20:37:35.210431+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

Read the header of methods_prompt.py, which defines JSON-RPC handlers for prompt, attachment, and respond operations. The module docstring notes that handler bodies reference server.py globals directly because they are rebound at install time via method_ctx.bind_module. The file is large (1274 lines, 66KB) and reading was truncated after the first 6 lines.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- File handles prompt / attachment / respond JSON-RPC handlers
- Handler bodies are rebound onto server.py globals at install time via method_ctx.bind_module
- Total lines: 1274, file size: 66390 bytes
- Only lines 1-6 returned; truncated, offset=7 needed to continue reading

## Concepts
- JSON-RPC handlers
- method_ctx.bind_module
- Python module globals rebinding

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 3 · Confidence: 1_
