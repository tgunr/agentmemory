---
type: CommandRun
title: Inspect TERMINAL_CWD in .env
description: Querying environment configuration via grep and python
resource: agentmemory://observation/obs_mxnsl1sy_85ab803af0a9
tags: ["environment variables", "shell script", "heredoc", ".env configuration", "commandrun"]
timestamp: 2026-12-14T21:36:00.610476+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 3
confidence: 1
---
# Summary

The user executed a shell command combined with a Python heredoc to inspect the TERMINAL_CWD value in the .env file. This was done to verify the current working directory setting within the Hermes environment configuration.

## Facts
- The file ~/.hermes/.env contains the configuration
- Line 193 defines TERMINAL_CWD
- The value of TERMINAL_CWD is '.' (current directory)

## Concepts
- environment variables
- shell script
- heredoc
- .env configuration

## Files
- `~/.hermes/.env`

_Importance: 3 · Confidence: 1_
