---
type: FileRead
title: Quick command execution handler in cli.py
description: Reading user-defined quick command processing with shell=True and env sanitization
resource: agentmemory://observation/obs_mt4ibkvj_8244e70025e3
tags: ["user-defined quick commands", "subprocess shell execution", "environment variable sanitization", "command argument substitution with shlex.quote", "sensitive text redaction", "fileread"]
timestamp: 2026-08-22T15:02:15.915738+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 6
confidence: 1
---
# Summary

Read the quick command execution section of cli.py showing how user-defined shell commands from config.yaml are executed with argument substitution, sanitized environment, output redaction, and Windows console suppression. This is security-relevant code because it runs shell commands with CLI process environment access.

## Facts
- File read: /Users/davec/.hermes/hermes-agent/cli.py at offset 12325
- Code handles quick commands that bypass the agent loop with no LLM call
- Substitutes $1/$@ placeholders (quoted and bare) using shlex.quote()
- Uses subprocess.run with shell=True, capture_output=True, timeout=30
- Sanitizes environment via build_subprocess_env() to prevent credential leakage
- Output is passed through redact_sensitive_text() before console printing
- Windows creationflags from windows_hide_flags() prevents console flash (#56747)

## Concepts
- user-defined quick commands
- subprocess shell execution
- environment variable sanitization
- command argument substitution with shlex.quote
- sensitive text redaction

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 6 · Confidence: 1_
