---
type: Error
title: Incorrect tool usage: terminal
description: Attempted to pass 'code' parameter to terminal tool instead of 'command'
resource: agentmemory://observation/obs_mtyr2h65_d2bc67113eb1
tags: ["tool parameter mismatch", "shell command execution", "error"]
timestamp: 2026-09-12T19:00:13.035351+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_140005
importance: 2
confidence: 1
---
# Summary

An error occurred because the tool call used the wrong parameter name for the terminal tool. The agent needs to retry the command using the 'command' parameter instead of 'code'.

## Facts
- User attempted to run a shell command sequence via the 'terminal' tool using the 'code' parameter.
- The 'terminal' tool requires the 'command' parameter for shell execution.
- The intended command involved checking 'himalaya' installation and reading a triage log file.

## Concepts
- tool parameter mismatch
- shell command execution

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 1_
