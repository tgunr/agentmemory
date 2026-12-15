---
type: Error
title: Terminal tool usage error
description: Incorrect parameter passed to terminal tool
resource: agentmemory://observation/obs_mtvdyu6b_81f9ce9c9d98
tags: ["tool call error", "parameter mismatch", "error"]
timestamp: 2026-09-10T10:30:09.729819+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_053002
importance: 2
confidence: 1
---
# Summary

The attempt to run a shell command via the terminal tool failed because the input was provided under the 'code' key instead of 'command'. This is a syntax error in the tool invocation that prevents the execution of the email-triage and himalaya checks.

## Facts
- The user attempted to use the 'code' parameter in the terminal tool
- Terminal tool requires the 'command' parameter for shell execution
- Suggested fix is to use 'execute_code' for Python or 'command' for shell

## Concepts
- tool call error
- parameter mismatch

_Importance: 2 · Confidence: 1_
