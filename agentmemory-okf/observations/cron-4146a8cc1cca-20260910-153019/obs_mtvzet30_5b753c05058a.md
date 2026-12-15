---
type: Error
title: Terminal tool usage error
description: Incorrect parameter passed to terminal tool
resource: agentmemory://observation/obs_mtvzet30_5b753c05058a
tags: ["tool usage error", "shell command execution", "error"]
timestamp: 2026-09-10T20:30:26.746976+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_153019
importance: 2
confidence: 1
---
# Summary

The agent attempted to run a shell command sequence to check for 'himalaya' and view triage logs using the wrong parameter key. The tool rejected the request, indicating that shell commands must be passed via 'command'.

## Facts
- The tool call attempted to use a 'code' parameter in the terminal tool.
- The terminal tool requires a 'command' parameter for shell execution.
- Python code execution should use execute_code(code=...) instead.

## Concepts
- tool usage error
- shell command execution

_Importance: 2 · Confidence: 1_
