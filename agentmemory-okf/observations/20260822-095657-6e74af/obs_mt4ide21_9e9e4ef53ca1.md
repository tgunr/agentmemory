---
type: CommandRun
title: Quick command exec handling in gateway/run.py
description: Read lines 17880-17960 showing shell command execution path for quick commands
resource: agentmemory://observation/obs_mt4ide21_9e9e4ef53ca1
tags: ["quick commands exec type", "shell command execution in gateway process", "slash command access control", "environment sanitization for credential leakage prevention", "commandrun"]
timestamp: 2026-08-22T15:03:40.390090+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 6
confidence: 1
---
# Summary

Read the quick command dispatch sink in gateway/run.py showing how exec-type quick commands execute shell commands in the gateway process with access control, argument substitution, sanitized environment, and output redaction. This matters because the gateway process holds all API keys, making this a security-sensitive code path.

## Facts
- File: ~/.hermes/hermes-agent/gateway/run.py, lines 17880-17960
- Quick commands with type "exec" run shell commands via asyncio.create_subprocess_shell in the gateway process
- Access control enforced via self._check_slash_access(source, command) before executing quick commands (#44727)
- User args substituted for $1/$@ placeholders (quoted and bare forms) using shlex.quote
- Environment sanitized via build_subprocess_env() from tools.environments.local to prevent API key leakage
- Subprocess output redacted via agent.redact.redact_sensitive_text
- 30-second timeout on subprocess communication

## Concepts
- quick commands exec type
- shell command execution in gateway process
- slash command access control
- environment sanitization for credential leakage prevention

## Files
- `~/.hermes/hermes-agent/gateway/run.py`

_Importance: 6 · Confidence: 1_
