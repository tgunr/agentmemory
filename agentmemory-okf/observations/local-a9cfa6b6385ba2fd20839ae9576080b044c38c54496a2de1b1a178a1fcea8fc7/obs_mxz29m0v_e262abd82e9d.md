---
type: Error
title: process_manage call failed - invalid action enum value
description: Argument validation rejected 'status' action for session proc_abf4b0138f5f
resource: agentmemory://observation/obs_mxz29m0v_e262abd82e9d
tags: ["process management", "argument validation", "enum validation", "error"]
timestamp: 2026-12-22T18:52:31.039088+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A process_manage tool call was blocked because the action parameter was set to 'status', which is not a valid enum value. The valid actions are list, poll, log, wait, kill, write, submit, close, and handoff. The call must be retried with arguments matching the parameters schema.

## Facts
- Tool call to process_manage failed argument validation at arguments.action (enum)
- Invalid action value: 'status' is not one of ['list', 'poll', 'log', 'wait', 'kill', 'write', 'submit', 'close', 'handoff']
- Session ID attempted: proc_abf4b0138f5f
- Tool was NOT invoked; call blocked before execution
- Tool call ID: call_62971d7b833461c66bad85e2

## Concepts
- process management
- argument validation
- enum validation

## Files
- `tool_call`

_Importance: 4 · Confidence: 1_
