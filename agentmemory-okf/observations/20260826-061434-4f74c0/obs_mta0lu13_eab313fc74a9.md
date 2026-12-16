---
type: FileRead
title: Read methods_tools.py implementation
description: Inspecting command dispatch logic in tui_gateway
resource: agentmemory://observation/obs_mta0lu13_eab313fc74a9
tags: ["command dispatch pattern", "environment sanitization", "subprocess execution", "sensitive data redaction", "plugin architecture", "fileread"]
timestamp: 2026-08-26T11:32:58.308890+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 5
confidence: 1
---
# Summary

The user inspected the implementation of the `command.dispatch` method in `methods_tools.py`. This reveals how the system handles quick commands, manages environment sanitization for security, and integrates with plugins.

## Facts
- The `command.dispatch` method handles command resolution and execution.
- Quick commands of type 'exec' run via subprocess with a sanitized environment via `build_subprocess_env` to prevent credential leakage.
- Subprocess execution uses `encoding="utf-8"` and `errors="replace"` to avoid crashes on Windows due to locale mismatches.
- Output from quick commands is redacted using `redact_sensitive_text` before being returned.
- Quick commands of type 'alias' return a target path/command.
- Plugin command handlers are resolved using `get_plugin_command_handler`.

## Concepts
- command dispatch pattern
- environment sanitization
- subprocess execution
- sensitive data redaction
- plugin architecture

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
