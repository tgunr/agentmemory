---
type: FileRead
title: CLI quick command exec implementation in cli.py
description: Lines 12325-12365 of /Users/davec/.hermes/hermes-agent/cli.py
resource: agentmemory://observation/obs_mt4blq4t_618943af581b
tags: ["CLI quick commands", "subprocess execution", "environment sanitization", "credential redaction", "shell command injection", "fileread"]
timestamp: 2026-08-22T11:54:11.978935+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

Read lines 12325-12365 of cli.py showing the quick command execution path. User-defined exec commands from config run via subprocess with shell=True, argument placeholder substitution, sanitized environment to protect API keys, Windows console-hiding flags, and output redaction. This is a security-sensitive code path where user-defined shell snippets execute in the CLI process context.

## Facts
- Code handles user-defined quick commands that bypass the agent loop with no LLM call
- Supports quick_commands of type "exec" read from config.yaml
- Substitutes $1 and $@ placeholders with user arguments using shlex.quote
- Runs subprocess with shell=True, capture_output, 30s timeout, utf-8 encoding
- Uses build_subprocess_env() from tools.environments.local to sanitize environment and prevent credential leakage
- Uses windows_hide_flags() from hermes_cli._subprocess_compat to prevent console flash on Windows (issue #56747)
- Redacts sensitive text from output using agent.redact.redact_sensitive_text

## Concepts
- CLI quick commands
- subprocess execution
- environment sanitization
- credential redaction
- shell command injection

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
