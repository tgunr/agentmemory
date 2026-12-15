---
type: Error
title: Incorrect tool usage: terminal
description: Failed command execution due to wrong parameter name
resource: agentmemory://observation/obs_mtzadc4q_5b4e4ed8b7f3
tags: ["tool invocation error", "shell command execution", "error"]
timestamp: 2026-09-13T04:00:32.424290+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_230023
importance: 2
confidence: 1
---
# Summary

The tool call failed because the agent passed a shell script using a 'code' key instead of a 'command' key. This is a syntax error in the tool invocation that prevents the execution of the environment check.

## Facts
- The agent attempted to use the 'code' parameter in the terminal tool
- The terminal tool requires the 'command' parameter for shell commands
- The intended operation was to check for 'himalaya' and inspect email triage logs

## Concepts
- tool invocation error
- shell command execution

_Importance: 2 · Confidence: 1_
