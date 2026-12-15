---
type: Error
title: Terminal tool parameter error
description: Attempted to use 'code' instead of 'command' in terminal tool
resource: agentmemory://observation/obs_mttu8n7q_4abb501ba340
tags: ["tool usage error", "CLI tool himalaya", "shell command execution", "error"]
timestamp: 2026-09-09T08:30:08.766896+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_033002
importance: 2
confidence: 1
---
# Summary

An error occurred because the terminal tool was invoked with a 'code' parameter, which is reserved for Python execution via execute_code. The command must be passed using the 'command' parameter for shell operations.

## Facts
- The tool 'terminal' was called with an incorrect parameter key 'code'.
- The tool requires the key 'command' for shell execution.
- The user intended to check for the 'himalaya' CLI and list accounts.

## Concepts
- tool usage error
- CLI tool himalaya
- shell command execution

_Importance: 2 · Confidence: 1_
