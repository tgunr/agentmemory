---
type: Error
title: Terminal tool usage error
description: Incorrect parameter passed to terminal tool
resource: agentmemory://observation/obs_mtt5lk1m_6d28f41359d6
tags: ["shell command execution", "tool parameter mismatch", "error"]
timestamp: 2026-09-08T21:00:20.793006+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_160014
importance: 1
confidence: 0.9
---
# Summary

The agent attempted to run a shell command using an incorrect argument key. The tool returned an error specifying that 'command' must be used for shell execution, while 'code' is reserved for Python via execute_code.

## Facts
- The tool 'terminal' received a 'code' parameter instead of the required 'command' parameter.
- The intended command was to check for 'himalaya' presence, list accounts, and cat a triage log file.

## Concepts
- shell command execution
- tool parameter mismatch

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 1 · Confidence: 0.9_
