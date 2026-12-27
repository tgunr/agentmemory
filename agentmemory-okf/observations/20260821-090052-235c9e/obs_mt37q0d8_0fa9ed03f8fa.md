---
type: FileRead
title: Read shell command execution logic in cli.py
description: Lines 12335-12364 of Hermes CLI agent file
resource: agentmemory://observation/obs_mt37q0d8_0fa9ed03f8fa
tags: ["subprocess shell execution", "environment variable sanitization", "sensitive text redaction", "user-defined quick commands", "fileread"]
timestamp: 2026-08-21T17:17:47.225807+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 6
confidence: 1
---
# Summary

Read a section of the Hermes CLI agent showing how quick commands from config.yaml are executed as shell snippets. The code intentionally uses shell=True for user-defined commands, substitutes $1/$@ placeholders with quoted user arguments, sanitizes the environment to avoid leaking API keys, and redacts sensitive text from output. This is security-relevant logic for command execution in the CLI process.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/cli.py
- File size: 999,932 bytes, 21,456 total lines; read was truncated at offset 12335
- Code executes user-defined quick commands via subprocess.run with shell=True
- Placeholders $1 and $@ are replaced with shlex.quote(user_args) before execution
- Environment is sanitized using build_subprocess_env() from tools.environments.local to prevent credential leakage
- Windows console flash is suppressed via windows_hide_flags() from hermes_cli._subprocess_compat
- Command output is passed through redact_sensitive_text from agent.redact

## Concepts
- subprocess shell execution
- environment variable sanitization
- sensitive text redaction
- user-defined quick commands

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 6 · Confidence: 1_
