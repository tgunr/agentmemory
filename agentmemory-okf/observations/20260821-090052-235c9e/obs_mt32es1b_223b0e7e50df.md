---
type: FileRead
title: Gateway quick command execution logic in run.py
description: Lines 17726-17775 of /Users/davec/.hermes/hermes-agent/gateway/run.py
resource: agentmemory://observation/obs_mt32es1b_223b0e7e50df
tags: ["asyncio subprocess execution", "environment variable sanitization", "credential leakage prevention", "output redaction", "quick command dispatch", "fileread"]
timestamp: 2026-08-21T14:49:05.132541+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 6
confidence: 1
---
# Summary

Read a section of the gateway run.py showing how quick commands are executed. Exec-type commands safely substitute user arguments, sanitize the environment to avoid leaking API keys, run in a subprocess with a 30s timeout, and redact sensitive output. Alias-type commands rewrite the event text and dispatch to the target command. This is security-sensitive code handling credential isolation and command execution.

## Facts
- File has 31096 total lines; read offset 17726-17775 (50 lines shown, truncated)
- Quick commands of type "exec" substitute $1 and $@ placeholders with user args using shlex.quote
- Environment is sanitized via build_subprocess_env from tools.environments.local to prevent credential leakage
- Commands run via asyncio.create_subprocess_shell with a 30-second timeout via asyncio.wait_for
- Command output is redacted using redact_sensitive_text from agent.redact before being returned
- Quick commands of type "alias" rewrite event.text and fall through to normal command dispatch

## Concepts
- asyncio subprocess execution
- environment variable sanitization
- credential leakage prevention
- output redaction
- quick command dispatch

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 6 · Confidence: 1_
