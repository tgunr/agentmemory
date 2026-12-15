---
type: Error
title: Terminal tool usage error
description: Incorrect parameter usage for terminal command
resource: agentmemory://observation/obs_mtw5uweh_a9b05157df00
tags: ["tool parameter mismatch", "shell command execution", "error"]
timestamp: 2026-09-10T23:30:55.238283+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_183047
importance: 2
confidence: 0.9
---
# Summary

The agent attempted to execute a shell command using the 'code' argument, which is reserved for Python execution via execute_code. The terminal tool rejected the request, requiring the 'command' parameter for shell operations.

## Facts
- The tool 'terminal' was called with a 'code' parameter instead of 'command'.
- The intended command was to read email-triage-lastrun.txt, check the date, and list Himalaya accounts.

## Concepts
- tool parameter mismatch
- shell command execution

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 0.9_
