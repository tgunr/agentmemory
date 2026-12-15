---
type: Error
title: Terminal tool usage error
description: Incorrect parameter usage for terminal command
resource: agentmemory://observation/obs_mtvw6w9t_f87b4dfe859b
tags: ["tool parameter error", "shell command execution", "error"]
timestamp: 2026-09-10T19:00:18.782370+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_140012
importance: 2
confidence: 1
---
# Summary

The attempt to check for 'himalaya' and read a triage log failed because the wrong argument name was passed to the terminal tool. This prevents the execution of the intended shell commands.

## Facts
- The agent attempted to use the 'code' parameter in the terminal tool
- The terminal tool requires the 'command' parameter for shell execution
- Error message suggests using 'execute_code' for Python or 'command' for shell

## Concepts
- tool parameter error
- shell command execution

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 1_
