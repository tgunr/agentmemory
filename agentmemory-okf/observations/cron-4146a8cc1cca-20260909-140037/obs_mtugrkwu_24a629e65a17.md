---
type: Error
title: Terminal tool usage error
description: Incorrect parameter usage for terminal command
resource: agentmemory://observation/obs_mtugrkwu_24a629e65a17
tags: ["shell command execution", "API parameter error", "himalaya cli", "error"]
timestamp: 2026-09-09T19:00:43.804512+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_140037
importance: 2
confidence: 1
---
# Summary

The agent attempted to execute a shell command using an invalid parameter 'code' instead of 'command'. This resulted in a tool error. The underlying intent was to inspect system logs and the 'himalaya' CLI status.

## Facts
- Attempted to use 'code' parameter in 'terminal' tool
- Terminal tool requires 'command' parameter for shell execution
- Intended command was to check email-triage logs, timestamp, and himalaya account list

## Concepts
- shell command execution
- API parameter error
- himalaya cli

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 1_
