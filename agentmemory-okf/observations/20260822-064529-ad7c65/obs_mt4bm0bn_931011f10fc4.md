---
type: CommandRun
title: Read cli.py quick command execution logic
description: Lines 12320-12380 of Hermes CLI handling exec/alias quick commands
resource: agentmemory://observation/obs_mt4bm0bn_931011f10fc4
tags: ["CLI quick commands", "subprocess execution", "command aliasing", "environment sanitization", "commandrun"]
timestamp: 2026-08-22T11:54:25.185076+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

The terminal command extracted a section of cli.py showing how the Hermes CLI processes user-defined quick commands. The code distinguishes between built-in commands (wake, busy, indicator) and config-defined quick commands of type exec or alias. Exec commands run through subprocess with a sanitized environment, output redaction, and argument placeholder substitution, while alias commands rewrite the invocation with a target command.

## Facts
- Command read lines 12320-12380 of /Users/davec/.hermes/hermes-agent/cli.py
- Code handles canonical commands: wake, busy, indicator, then falls through to user-defined quick commands
- Quick commands support type "exec" which runs via subprocess.run with shell=True, 30s timeout, and sanitized environment
- Quick commands support type "alias" which rewrites the invocation with a target path and user arguments
- Exec mode substitutes $1 and $@ placeholders with user args using shlex.quote
- Command output is redacted via agent.redact.redact_sensitive_text before printing
- subprocess uses build_subprocess_env() from tools.environments.local to sanitize env and prevent credential leakage
- Windows console flash is hidden via windows_hide_flags() from hermes_cli._subprocess_compat

## Concepts
- CLI quick commands
- subprocess execution
- command aliasing
- environment sanitization

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
