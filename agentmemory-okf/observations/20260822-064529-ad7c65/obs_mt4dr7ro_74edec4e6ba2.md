---
type: FileRead
title: cli.py command dispatch: quick commands and MoA/subgoal/skin handling
description: Lines 12310-12400 of cli.py showing command routing and quick command execution
resource: agentmemory://observation/obs_mt4dr7ro_74edec4e6ba2
tags: ["CLI command dispatch", "quick commands", "subprocess sanitization", "MoA one-shot", "fileread"]
timestamp: 2026-08-22T12:54:27.345860+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 4
confidence: 1
---
# Summary

Read a section of cli.py showing the command dispatch logic. After handling special commands (MoA, subgoal, skin, etc.), unknown commands fall through to user-defined quick commands from config. Quick exec commands run in a sanitized subprocess environment with output redaction, preventing credential leakage.

## Facts
- File: /Users/davec/.hermes/hermes-agent/cli.py, lines 12310-12400
- Handles canonical commands: subgoal, skin, voice, wake, busy, indicator
- MoA one-shot queues payload and restores previous model after turn
- User-defined quick commands (exec type) run via subprocess with 30s timeout
- Quick commands substitute $1/$@ placeholders with shlex-quoted user args
- Env sanitized via build_subprocess_env(); output redacted via redact_sensitive_text

## Concepts
- CLI command dispatch
- quick commands
- subprocess sanitization
- MoA one-shot

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 4 · Confidence: 1_
