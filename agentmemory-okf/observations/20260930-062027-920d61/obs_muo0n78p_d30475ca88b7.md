---
type: Error
title: Terminal approval cancelled after hard interrupt in agent.log
description: Log inspection of ~/.hermes/logs/agent.log around 06:19:3x
resource: agentmemory://observation/obs_muo0n78p_d30475ca88b7
tags: ["terminal approval cancellation", "hard interrupt", "_CancelledPreparation", "relay runtime", "tool executor", "error"]
timestamp: 2026-09-30T11:22:30.886668+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

A log inspection captured a hard user interrupt (explicit stop) that cancelled an in-flight terminal tool approval, preventing the command from starting. The _CancelledPreparation error propagated through the relay/runtime and tool_executor layers, producing a logged traceback but no command execution.

## Facts
- WebSocket peer 127.0.0.1:60805 closed at 06:19:32 with reason client_disconnect (code 1012); messages=777, parse_errors=0, dispatch_crashes=0, detached_sessions=3
- Hard interrupt requested at 06:19:32:803: explicit stop requested
- Terminal tool call in session 20260930_060532_5f863d failed: "Terminal approval preparation cancelled; command was not started"
- RuntimeError internal error _CancelledPreparation raised in relay_runtime.py run_in_session_async
- Exception propagated through tool_executor.py _run_sequential_call and _poll_sequential_future
- Traceback spans relay_tools.py, relay_llm.py, relay_runtime.py, tool_executor.py

## Concepts
- terminal approval cancellation
- hard interrupt
- _CancelledPreparation
- relay runtime
- tool executor

## Files
- `~/.hermes/logs/agent.log`
- `/Users/davec/.hermes/hermes-agent/agent/relay_tools.py`
- `/Users/davec/.hermes/hermes-agent/agent/relay_llm.py`
- `/Users/davec/.hermes/hermes-agent/agent/relay_runtime.py`
- `/Users/davec/.hermes/hermes-agent/agent/tool_executor.py`

_Importance: 5 · Confidence: 1_
