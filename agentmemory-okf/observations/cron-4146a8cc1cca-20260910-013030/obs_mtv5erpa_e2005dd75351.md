---
type: Error
title: Terminal tool usage error
description: Incorrect parameter passed to terminal tool
resource: agentmemory://observation/obs_mtv5erpa_e2005dd75351
tags: ["tool usage error", "shell command execution", "error"]
timestamp: 2026-09-10T06:30:36.476774+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_013030
importance: 2
confidence: 0.9
---
# Summary

The agent attempted to run a shell command using the 'code' key, which is reserved for Python execution. The terminal tool requires the 'command' key for shell operations. This is a syntax error in tool usage.

## Facts
- The tool 'terminal' was called with a 'code' parameter instead of 'command'.
- The intended command was to check 'himalaya' installation and read triage logs.

## Concepts
- tool usage error
- shell command execution

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 0.9_
