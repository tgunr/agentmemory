---
type: Error
title: Terminal tool usage error
description: Incorrect parameter usage for terminal command
resource: agentmemory://observation/obs_mtvpsa6p_da0c0b5e440c
tags: ["tool parameter mismatch", "shell command execution", "error"]
timestamp: 2026-09-10T16:00:59.278624+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_110050
importance: 2
confidence: 1
---
# Summary

The agent attempted to run a shell command using a 'code' parameter, which is invalid for the terminal tool. This caused a tool invocation error, preventing the execution of himalaya account checks and email triage logs.

## Facts
- Attempted to use 'code' parameter with the terminal tool
- Terminal tool requires 'command' parameter for shell execution
- Error message suggests using execute_code for Python or fixing terminal parameter

## Concepts
- tool parameter mismatch
- shell command execution

_Importance: 2 · Confidence: 1_
