---
type: FileRead
title: Read bang shell mode tests (lines 70-166)
description: tests/hermes_cli/test_bang_shell_mode.py
resource: agentmemory://observation/obs_mufd7yv2_d909a0410a19
tags: ["bang shell mode", "subprocess execution", "pytest monkeypatch", "fileread"]
timestamp: 2026-09-24T10:04:39.609056+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Read a portion of the bang shell mode test suite covering enablement gating, command execution behavior, and CLI handler scaffolding. Tests verify streaming output, stderr merging, exit codes, cwd handling, sanitizer failure, and context-based enablement.

## Facts
- bang_shell_enabled() returns True in plain CLI and False when HERMES_GATEWAY_SESSION, HERMES_CRON_SESSION, or HERMES_SESSION_PLATFORM is set
- run_bang_command streams stdout/stderr to writer, returns exit code, supports cwd with fallback on missing directory
- Missing tools.environments.local sanitizer blocks launch, returns 127, prints "failed to run command"
- CLI handler tests use _make_cli() building a minimal HermesCLI via __new__ with config, console (MagicMock), agent, session_id, conversation_history

## Concepts
- bang shell mode
- subprocess execution
- pytest monkeypatch

## Files
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_bang_shell_mode.py`

_Importance: 4 · Confidence: 1_
