---
type: Error
title: Terminal tool usage error
description: Incorrect parameter name used for terminal command
resource: agentmemory://observation/obs_mtvnn8il_bda7974c42e5
tags: ["shell command execution", "API parameter error", "error"]
timestamp: 2026-09-10T15:01:04.603648+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_100052
importance: 2
confidence: 1
---
# Summary

The agent attempted to run shell commands using an invalid parameter key 'code'. The terminal tool rejected the request, requiring a correction to use the 'command' parameter for shell execution.

## Facts
- The tool 'terminal' was called with a 'code' parameter instead of 'command'.
- The intended command was to check triage logs and list Himalaya accounts.
- Error message clarifies that 'code' is for 'execute_code' (Python) and 'command' is for shell commands.

## Concepts
- shell command execution
- API parameter error

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 1_
