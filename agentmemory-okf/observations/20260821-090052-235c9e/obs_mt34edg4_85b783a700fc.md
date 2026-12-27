---
type: FileRead
title: command.dispatch method in TUI gateway methods_tools.py
description: Read lines 432-521 of 2574 from methods_tools.py
resource: agentmemory://observation/obs_mt34edg4_85b783a700fc
tags: ["command dispatch", "quick commands subprocess security", "credential redaction", "TUI gateway", "plugin commands", "skill bundles", "fileread"]
timestamp: 2026-08-21T15:44:45.456494+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 6
confidence: 1
---
# Summary

Read the command.dispatch implementation which routes commands through quick commands, plugins, or skill bundles. The code includes security hardening for subprocess execution: sanitized environment, lossy UTF-8 decoding, output redaction, and size limits to prevent credential leakage and crashes on locale-mismatched Windows.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py, 2574 lines, 100577 bytes
- Method command.dispatch handles quick commands (exec/alias), plugin commands, and skill bundle dispatch
- Exec type uses subprocess.run with shell=True, 30s timeout, stdin=DEVNULL, UTF-8 lossy decode (errors="replace")
- Security: env sanitized via build_subprocess_env() to prevent credential leakage; output redacted with redact_sensitive_text(); output capped at 4000 chars
- Error code 4018 used for command dispatch failures; continuation at offset=522

## Concepts
- command dispatch
- quick commands subprocess security
- credential redaction
- TUI gateway
- plugin commands
- skill bundles

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 6 · Confidence: 1_
