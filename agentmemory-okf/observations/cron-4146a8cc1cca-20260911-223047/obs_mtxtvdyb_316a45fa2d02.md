---
type: Error
title: Terminal command usage error
description: Invalid parameter key for terminal tool
resource: agentmemory://observation/obs_mtxtvdyb_316a45fa2d02
tags: ["tool invocation error", "shell command execution", "error"]
timestamp: 2026-09-12T03:30:54.941819+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_223047
importance: 2
confidence: 0.9
---
# Summary

The tool call failed because the terminal tool expects a 'command' parameter for shell execution, whereas 'code' is used for Python execution via execute_code. This is a syntax error in tool invocation that requires correction.

## Facts
- The agent attempted to use 'code' instead of 'command' as the parameter key for the terminal tool.
- The intended command was to inspect email triage logs, check the date, and list Himalaya accounts.

## Concepts
- tool invocation error
- shell command execution

_Importance: 2 · Confidence: 0.9_
