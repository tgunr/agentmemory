---
type: FileRead
title: Read gateway bang shell idle command tests
description: tests/gateway/test_bang_shell.py
resource: agentmemory://observation/obs_muflxtcx_ccdb49035ae1
tags: ["bang shell", "gateway idle commands", "pytest async tests", "fileread"]
timestamp: 2026-09-24T14:08:42.461566+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 2
confidence: 1
---
# Summary

The file contains async tests verifying that gateway bang-shell commands short-circuit idle command dispatch. It checks approved output replacement, plain prompt pass-through, blocked command messages, and literal double-bang handling.

## Facts
- Defines a minimal GatewayRunner test double via object.__new__ with stubbed command dispatch methods.
- Tests _hm_dispatch_idle_commands for "!pwd", normal prompt, disapproved "!rm -rf /", and literal "!!".
- On approved bang command, event.text becomes command output and reply is None.
- On disapproved command, event.text becomes the approval message and handled is True.

## Concepts
- bang shell
- gateway idle commands
- pytest async tests

## Files
- `tests/gateway/test_bang_shell.py`

_Importance: 2 · Confidence: 1_
