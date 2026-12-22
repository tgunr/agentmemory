---
type: FileRead
title: Read browser_tool_session.py session management module
description: Hermes agent-browser daemon spawn and per-backend session handling
resource: agentmemory://observation/obs_mudtp7di_3e0fc5779024
tags: ["agent-browser session management", "Chromium sandbox bypass", "daemon spawn and backend session creation", "import cycle avoidance via _bt facade", "fileread"]
timestamp: 2026-09-23T08:10:25.295792+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

Read the browser_tool_session.py module, which manages agent-browser daemon spawning and per-backend session creation for local/lightpanda/CDP/cloud backends. The module provides sandbox bypass detection for restricted environments, command output file handling, and timeout error formatting. This file was extracted from browser_tool.py to isolate session management concerns while using _bt to resolve facade state without import cycles.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tools/browser_tool_session.py
- Module split out of tools/browser_tool.py; facade-owned state read through _bt (tools.browser_tool) to avoid import cycles
- Imports backend modules: browser_tool_cdp, browser_tool_cloud, browser_tool_install, browser_tool_lifecycle, browser_tool_lightpanda_fallback, browser_tool_real_profile, browser_tool_snapshot
- Implements Chromium sandbox bypass logic for root/Docker/AppArmor userns environments via _needs_chromium_sandbox_bypass() and _apply_chromium_sandbox_args()
- Handles agent-browser stdout/stderr temp file reading and cleanup (_read_command_output_files, _unlink_command_output_files)
- Formats actionable timeout error messages from captured daemon output (_format_browser_timeout_error)
- Defines Docker pull constant (ghcr.io/nousresearch/hermes-agent:latest) and Chromium install hint strings

## Concepts
- agent-browser session management
- Chromium sandbox bypass
- daemon spawn and backend session creation
- import cycle avoidance via _bt facade

## Files
- `/Users/davec/.hermes/hermes-agent/tools/browser_tool_session.py`

_Importance: 5 · Confidence: 1_
