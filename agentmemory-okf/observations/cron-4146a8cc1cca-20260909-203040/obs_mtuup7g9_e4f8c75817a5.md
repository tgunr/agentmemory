---
type: Error
title: Terminal tool usage error
description: Incorrect parameter passed to terminal tool
resource: agentmemory://observation/obs_mtuup7g9_e4f8c75817a5
tags: ["tool schema error", "shell command execution", "error"]
timestamp: 2026-09-10T01:30:47.670659+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_203040
importance: 2
confidence: 1
---
# Summary

An attempt was made to read a log file via the terminal tool, but the call failed due to a schema mismatch. The agent used the 'code' key instead of the required 'command' key for shell execution.

## Facts
- The agent attempted to use 'code' parameter instead of 'command' parameter in the terminal tool.
- The intended command was 'cat ~/.hermes/email-triage-lastrun.txt'.
- Error message indicates 'execute_code' should be used for Python, while 'terminal' requires 'command'.

## Concepts
- tool schema error
- shell command execution

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 1_
