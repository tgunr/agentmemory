---
type: Error
title: Terminal tool usage error
description: Incorrect parameter passed to terminal tool
resource: agentmemory://observation/obs_mtv8muo4_eddbf0764357
tags: ["tool usage error", "shell command execution", "error"]
timestamp: 2026-09-10T08:00:52.417417+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_030046
importance: 2
confidence: 1
---
# Summary

An attempt was made to execute shell commands using an invalid parameter name for the terminal tool. The agent needs to retry using the 'command' parameter for shell execution.

## Facts
- The user attempted to use the 'code' parameter instead of 'command' in the terminal tool.
- The command intended was to inspect email-triage-lastrun.txt and list himalaya accounts.
- The error message specifies that 'execute_code' should be used for Python code, while 'command' should be used for shell commands.

## Concepts
- tool usage error
- shell command execution

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 1_
