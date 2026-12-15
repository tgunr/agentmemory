---
type: Error
title: Terminal tool usage error
description: Incorrect parameter usage in terminal call
resource: agentmemory://observation/obs_mtul2gi1_e9520e1acebb
tags: ["tool parameter error", "shell command execution", "error"]
timestamp: 2026-09-09T21:01:09.766468+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_160057
importance: 2
confidence: 0.9
---
# Summary

The attempt to run a shell command via the terminal tool failed because the agent used the 'code' parameter, which is reserved for Python execution. The agent must retry using the 'command' parameter for shell execution.

## Facts
- The tool 'terminal' was called with a 'code' parameter instead of 'command'.
- The intended command was to inspect email triage logs, check date, find 'himalaya' path, and list accounts.

## Concepts
- tool parameter error
- shell command execution

_Importance: 2 · Confidence: 0.9_
