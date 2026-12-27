---
type: FileRead
title: Read test_skill_slash_offloop.py gateway test
description: Regression test ensuring skill-slash fallthrough does not block the gateway event loop (#111091)
resource: agentmemory://observation/obs_mufdqo7o_6d7e63e4832e
tags: ["event loop offloading", "skill slash commands", "gateway command dispatch", "asyncio threading", "fileread"]
timestamp: 2026-09-24T10:19:12.271012+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

This test verifies that unavailable-skill scanning for slash commands is offloaded from the gateway event loop, so the loop can tick while the scan runs. It also confirms known/registered commands skip the scan entirely.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tests/gateway/test_skill_slash_offloop.py (64 lines)
- Tests GatewayRunner._hm_dispatch_idle_commands using a stubbed runner with mocked _hm_resolve_command, _hm_dispatch_canonical_command, and _hm_dispatch_quick_and_plugin_commands
- Patches gateway.run._check_unavailable_skill with a slow scan that waits up to 1s for a loop tick event
- Registered command "steer" returns before any filesystem walk, leaving scanned empty
- Unknown command "no-such-skill" triggers the scan off-loop; loop remains free during scan (loop_was_free == [True])
- Final assertion: scanned == ["no-such-skill"], handled is truthy, reply contains "Unknown command"

## Concepts
- event loop offloading
- skill slash commands
- gateway command dispatch
- asyncio threading

## Files
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_skill_slash_offloop.py`

_Importance: 5 · Confidence: 1_
