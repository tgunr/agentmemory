---
type: Error
title: Terminal tool execution traceback in hermes-agent
description: errors.log tail showing failed terminal dispatch through middleware chain
resource: agentmemory://observation/obs_muo0luuw_c90129afed6f
tags: ["terminal tool execution", "middleware chain", "relay tools", "prepare_current_terminal", "Python traceback", "error"]
timestamp: 2026-09-30T11:21:28.181315+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

A terminal tool call failed while running through the hermes-agent middleware and relay chain. The traceback ends at prepare_current_terminal(ref) inside _dispatch_authorized_once, but the actual exception and its message were cut off by the 80-line tail limit. A longer tail or grep for the exception class is needed to identify the root cause.

## Facts
- Traceback originates in tools/thread_context.py _runner (line 72) and propagates through agent/terminal_approval_batch.py run (line 81)
- Middleware chain: hermes_cli/middleware.py run_tool_execution_middleware (line 147) -> _run_execution_chain (line 168) -> tool_executor.py _hermes_pipeline (line 806)
- Relay layer: agent/relay_tools.py execute (line 57) raises callback_error; nemo_relay _event_sanitizer_context.py invokes callback
- Final visible frame: agent/tool_executor.py _dispatch_authorized_once (line 745) calling prepare_current_terminal(ref)
- Traceback is truncated; the actual exception type/message is not visible in this tail
- Log file: /Users/davec/.hermes/logs/errors.log

## Concepts
- terminal tool execution
- middleware chain
- relay tools
- prepare_current_terminal
- Python traceback

## Files
- `/Users/davec/.hermes/logs/errors.log`
- `/Users/davec/.hermes/hermes-agent/agent/tool_executor.py`
- `/Users/davec/.hermes/hermes-agent/agent/terminal_approval_batch.py`
- `/Users/davec/.hermes/hermes-agent/tools/thread_context.py`

_Importance: 5 · Confidence: 1_
