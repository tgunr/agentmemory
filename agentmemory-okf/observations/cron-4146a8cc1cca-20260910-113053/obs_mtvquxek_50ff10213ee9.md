---
type: Error
title: Terminal command execution error
description: Incorrect parameter usage for terminal tool
resource: agentmemory://observation/obs_mtvquxek_50ff10213ee9
tags: ["tool parameter mismatch", "shell command execution", "error"]
timestamp: 2026-09-10T16:31:02.296824+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_113053
importance: 2
confidence: 0.9
---
# Summary

The agent attempted to run a shell command using the wrong parameter key for the terminal tool. The execution failed because 'terminal' expects 'command', whereas 'code' is reserved for 'execute_code'.

## Facts
- The tool 'terminal' was called with a 'code' parameter instead of 'command'.
- The intention was to check email-triage logs, current date, and himalaya account list.

## Concepts
- tool parameter mismatch
- shell command execution

_Importance: 2 · Confidence: 0.9_
