---
type: CommandRun
title: Read first 50 lines of codex app-server live events test
description: Executed sed on tests/tui_gateway/test_codex_app_server_live_events.py
resource: agentmemory://observation/obs_muol2zjw_6273e61532f7
tags: ["pytest", "TUI gateway", "event bridge", "tool lifecycle", "commandrun"]
timestamp: 2026-09-30T20:54:39.736356+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

A code execution read the head of a pytest file that drives the merged app-server event bridge through real TUI gateway callbacks. The test verifies stable tool lifecycle events (tool.start/tool.complete) and was adapted from PR #65412. This establishes context for how the TUI gateway sessions and Codex app-server bridge are tested.

## Facts
- Command: sed -n '1,50p' /Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_codex_app_server_live_events.py
- Exit code: 0; output 1486 bytes, not truncated
- Test file is a cross-layer regression for Codex app-server tool cards in the TUI
- Test grafts from PR #65412 (@HaiderSultanArc)
- Test name: test_codex_bridge_emits_one_authoritative_tui_tool_lifecycle
- Imports make_codex_app_server_event_bridge from agent.codex_runtime and server from tui_gateway
- Asserts stable tool IDs flow into tool.start/tool.complete TUI events

## Concepts
- pytest
- TUI gateway
- event bridge
- tool lifecycle

## Files
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_codex_app_server_live_events.py`

_Importance: 4 · Confidence: 1_
