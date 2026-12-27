---
type: FileRead
title: Read gateway quick command exec logic in run.py
description: Lines 17726-17760 of /Users/davec/.hermes/hermes-agent/gateway/run.py
resource: agentmemory://observation/obs_mt34m4ck_0ef3a052e445
tags: ["subprocess execution", "environment sanitization", "credential leakage prevention", "output redaction", "fileread"]
timestamp: 2026-08-21T15:50:46.912666+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 6
confidence: 1
---
# Summary

Read the quick command execution section of the gateway run.py file. This code path takes exec-type quick commands, substitutes user arguments for $1/$@ placeholders, sanitizes the environment to prevent API key leakage, runs the command in a subprocess with a 30-second timeout, and redacts sensitive output before returning it. This is a security-critical execution path in the agent gateway.

## Facts
- File: /Users/davec/.hermes/hermes-agent/gateway/run.py, 31096 lines, 1504830 bytes
- Read range: lines 17726-17760, truncated, continue at offset 17761
- Quick commands with type "exec" run via asyncio.create_subprocess_shell
- User args substituted for $1 and $@ placeholders using shlex.quote
- Environment sanitized via build_subprocess_env() from tools.environments.local to prevent credential leakage
- Command output redacted via agent.redact.redact_sensitive_text
- Execution has a 30-second timeout with TimeoutError handling

## Concepts
- subprocess execution
- environment sanitization
- credential leakage prevention
- output redaction

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 6 · Confidence: 1_
