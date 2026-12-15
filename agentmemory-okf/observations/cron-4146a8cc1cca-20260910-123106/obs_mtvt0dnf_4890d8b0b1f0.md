---
type: Error
title: Terminal tool usage error
description: Incorrect parameter used for terminal command
resource: agentmemory://observation/obs_mtvt0dnf_4890d8b0b1f0
tags: ["tool parameter error", "shell command execution", "error"]
timestamp: 2026-09-10T17:31:15.864824+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_123106
importance: 2
confidence: 0.9
---
# Summary

The agent attempted to run a shell script via the terminal tool using a Python-style 'code' argument. This resulted in a parameter mismatch error, indicating that shell commands must be passed via the 'command' key.

## Facts
- The tool 'terminal' was called with a 'code' parameter instead of 'command'.
- The intended command was to check for 'himalaya', read a triage log, and list accounts.

## Concepts
- tool parameter error
- shell command execution

_Importance: 2 · Confidence: 0.9_
