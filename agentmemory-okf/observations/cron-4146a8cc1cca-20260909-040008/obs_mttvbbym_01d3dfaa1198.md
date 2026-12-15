---
type: Error
title: Terminal tool usage error
description: Incorrect parameter passed to terminal tool
resource: agentmemory://observation/obs_mttvbbym_01d3dfaa1198
tags: ["tool parameter error", "shell command execution", "error"]
timestamp: 2026-09-09T09:00:13.770992+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_040008
importance: 2
confidence: 0.9
---
# Summary

The attempt to run a shell command to check 'himalaya' account status failed because the tool input schema was violated. The command was passed as 'code' rather than 'command'.

## Facts
- The tool 'terminal' was called with a 'code' parameter instead of a 'command' parameter.
- The error message suggests using 'execute_code' for Python or 'terminal(command=...)' for shell commands.

## Concepts
- tool parameter error
- shell command execution

_Importance: 2 · Confidence: 0.9_
