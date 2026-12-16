---
type: Error
title: Terminal tool usage error
description: Incorrect parameter usage in terminal command
resource: agentmemory://observation/obs_mtsttm61_c4e0d6b0b53f
tags: ["tool parameter mismatch", "shell command execution", "error"]
timestamp: 2026-09-08T15:30:41.398197+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_103032
importance: 2
confidence: 1
---
# Summary

The terminal tool call failed because it was provided with a 'code' parameter instead of 'command'. This error identifies a syntax mismatch in how the tool is being invoked for shell operations.

## Facts
- The agent attempted to use the 'code' parameter in the terminal tool.
- The terminal tool expects a 'command' parameter for shell commands.
- The agent intended to check email triage logs and list himalaya accounts.

## Concepts
- tool parameter mismatch
- shell command execution

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 1_
