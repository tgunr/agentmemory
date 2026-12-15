---
type: Error
title: Terminal command syntax error
description: Attempted to use 'code' parameter instead of 'command' in terminal tool
resource: agentmemory://observation/obs_mtvu2zgs_9ddf953b3852
tags: ["tool call syntax error", "shell command execution", "error"]
timestamp: 2026-09-10T18:01:17.065862+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_130108
importance: 2
confidence: 0.9
---
# Summary

The agent attempted to run a shell command via the terminal tool using an incorrect parameter name ('code' instead of 'command'). This resulted in a tool usage error, preventing the execution of the account check and file read.

## Facts
- The tool call used the parameter 'code' instead of the required 'command' for the terminal tool.
- The intended command was to check for 'himalaya' and list accounts, then read a triage log file.

## Concepts
- tool call syntax error
- shell command execution

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 0.9_
