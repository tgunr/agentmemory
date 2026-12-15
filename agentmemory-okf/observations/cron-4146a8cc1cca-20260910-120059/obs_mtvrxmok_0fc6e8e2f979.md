---
type: Error
title: Terminal tool usage error
description: Incorrect parameter usage in terminal command
resource: agentmemory://observation/obs_mtvrxmok_0fc6e8e2f979
tags: ["tool invocation error", "shell command syntax", "error"]
timestamp: 2026-09-10T17:01:07.985724+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_120059
importance: 2
confidence: 1
---
# Summary

The attempt to run a shell command to inspect email triage logs and himalaya account status failed because the input used the 'code' key instead of the 'command' key. This is a syntax error in the tool invocation.

## Facts
- Tool 'terminal' received 'code' parameter instead of 'command'
- Input attempted to read email triage logs and list himalaya accounts
- Error suggests using execute_code for Python or 'command' for shell

## Concepts
- tool invocation error
- shell command syntax

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 1_
