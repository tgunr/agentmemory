---
type: FileRead
title: Read /reload-mcp confirmation logic in methods_tools.py
description: Lines 100-119 of tui_gateway/methods_tools.py via read_file tool
resource: agentmemory://observation/obs_mt39g5ff_fa2e80dea15f
tags: ["MCP reload confirmation gate", "prompt cache invalidation", "config toggle approvals.mcp_reload_confirm", "hermes_cli.config.load_config", "fileread"]
timestamp: 2026-08-21T18:06:06.456094+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

Read a slice of methods_tools.py revealing the /reload-mcp tool's confirmation gate. The code checks the approvals.mcp_reload_confirm config (default true) and requires either confirm=true in params or the config set to false, otherwise emitting a warning to the transcript rather than reloading silently. This is a safety mechanism for prompt cache invalidation.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- File size: 101056 bytes, total lines: 2588, truncated output
- Read offset: 100, limit: 20; content shows lines 100-119
- /reload-mcp invalidates the prompt cache for the session
- approvals.mcp_reload_confirm config toggle defaults to true
- If confirm=true is not passed and toggle is on, a warning is surfaced to the transcript instead of silent reload
- Config loaded via hermes_cli.config.load_config; fallback sets confirm_required=True on exception
- Hint suggests continuing read at offset=120

## Concepts
- MCP reload confirmation gate
- prompt cache invalidation
- config toggle approvals.mcp_reload_confirm
- hermes_cli.config.load_config

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_
