---
type: Error
title: Terminal command execution failure
description: Incorrect parameter usage for terminal tool
resource: agentmemory://observation/obs_mtw4s7f3_8fbe9ca8d3fd
tags: ["CLI tool usage", "parameter mismatch", "error"]
timestamp: 2026-09-10T23:00:49.932914+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_180043
importance: 2
confidence: 1
---
# Summary

The attempt to run a shell pipeline to check himalaya account status and read a triage log failed because the tool was called with the wrong argument key. The command intended to check 'himalaya' and a local hermes log file.

## Facts
- User attempted to use 'code' parameter in terminal tool
- Terminal tool requires 'command' parameter for shell execution
- Error message suggests using execute_code for Python or 'command' for shell

## Concepts
- CLI tool usage
- parameter mismatch

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 1_
