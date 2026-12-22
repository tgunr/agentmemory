---
type: FileRead
title: _run_quick_command method reads user-defined command execution logic
description: Reading cli.py lines 3285-3324 of 4764 total lines
resource: agentmemory://observation/obs_mu6wii2e_2ce8182dd51e
tags: ["subprocess shell execution", "quick command execution", "config.yaml command handling", "Python CLI tool", "fileread"]
timestamp: 2026-09-18T11:54:48.178401+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 3
confidence: 1
---
# Summary

Read the _run_quick_command method from cli.py which executes user-defined quick commands from config.yaml. The method supports alias (command re-dispatch) and exec (shell execution) types, with exec using subprocess.run with shell=True, 30-second timeout, sanitized environment, and sensitive text redaction before console output.

## Facts
- File: /Users/davec/.hermes/hermes-agent/cli.py (4764 lines, 224805 bytes)
- Method _run_quick_command handles user-defined quick commands from config.yaml
- Supports "alias" type which re-dispatches to a target command via process_command
- Supports "exec" type which runs shell snippet via subprocess.run with shell=True
- subprocess.run uses 30s timeout, sanitized env via build_subprocess_env(), and windows_hide_flags() (#56747)
- Command output is redacted via redact_sensitive_text before console printing
- Read range: lines 3285-3324, truncated, next offset 3325

## Concepts
- subprocess shell execution
- quick command execution
- config.yaml command handling
- Python CLI tool

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 3 · Confidence: 1_
