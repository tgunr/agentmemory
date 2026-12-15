---
type: Error
title: Terminal command execution error
description: Incorrect parameter usage in terminal tool
resource: agentmemory://observation/obs_mttntun9_f6387fc38813
tags: ["shell command execution", "API parameter error", "error"]
timestamp: 2026-09-09T05:30:40.866932+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_003034
importance: 2
confidence: 0.9
---
# Summary

The attempt to inspect email triage logs and Himalaya account lists via the terminal failed because the tool call used the wrong argument key. This prevents the agent from verifying the last run status or account configurations.

## Facts
- The user attempted to call the terminal tool using a 'code' parameter instead of 'command'.
- The error message suggests using execute_code for Python or the 'command' parameter for shell commands.

## Concepts
- shell command execution
- API parameter error

_Importance: 2 · Confidence: 0.9_
