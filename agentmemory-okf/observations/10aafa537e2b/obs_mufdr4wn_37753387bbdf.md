---
type: file_write
title: Added bang shell gateway dispatch tests
description: Tests _hm_dispatch_idle_commands routing for local shell output
resource: agentmemory://observation/obs_mufdr4wn_37753387bbdf
tags: ["pytest async tests", "mocking", "bang shell dispatch", "gateway inbound commands", "file_write"]
timestamp: 2026-09-24T10:19:33.905786+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

A new test module was added to verify that GatewayInboundMixin._hm_dispatch_idle_commands routes ! commands through the bang shell path. It checks successful command output replacement, unchanged plain prompts, blocked disapproved commands, and literal handling of !!. The tests use mocked runner helpers and bang shell functions to isolate dispatch behavior.

## Facts
- Wrote tests/gateway/test_bang_shell.py with four async pytest tests.
- Tests cover successful !pwd execution, plain prompt passthrough, disapproved command blocking, and literal !! handling.
- Mocks gateway.bang_shell.run_bang_command and check_bang_approval plus GatewayRunner helper methods.
- Assertions verify handled/reply values and resulting event.text.

## Concepts
- pytest async tests
- mocking
- bang shell dispatch
- gateway inbound commands

## Files
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_bang_shell.py`

_Importance: 5 · Confidence: 1_
