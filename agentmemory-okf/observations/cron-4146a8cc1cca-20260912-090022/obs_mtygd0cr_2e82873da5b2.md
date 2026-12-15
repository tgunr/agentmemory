---
type: Error
title: Terminal tool usage error
description: Incorrect parameter usage for terminal command
resource: agentmemory://observation/obs_mtygd0cr_2e82873da5b2
tags: ["shell command execution", "tool parameter error", "error"]
timestamp: 2026-09-12T14:00:28.680902+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_090022
importance: 2
confidence: 1
---
# Summary

An attempt was made to check for the 'himalaya' CLI, list accounts, and read a triage log file via the terminal. The command failed because the tool was called with 'code' instead of 'command'.

## Facts
- The user attempted to run a shell command using the 'code' parameter in the terminal tool.
- The terminal tool requires the 'command' parameter for shell execution.
- The error message suggests using 'execute_code' if Python code was intended.

## Concepts
- shell command execution
- tool parameter error

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 1_
