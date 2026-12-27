---
type: CommandRun
title: Found _BANG_EXEC_TIMEOUT constant definition
description: grep search in methods_prompt.py
resource: agentmemory://observation/obs_muol3z90_1372ff375da6
tags: ["bang shell timeout", "constant definition", "grep search", "commandrun"]
timestamp: 2026-09-30T20:55:26.002187+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

A code execution grep searched methods_prompt.py for the bang shell execution timeout constant and the bang_command assignment. It found _BANG_EXEC_TIMEOUT = 120 at line 574, documented to match the default timeout in hermes_cli.bang_shell. The bang_command = pattern produced no matches.

## Facts
- _BANG_EXEC_TIMEOUT = 120 defined at line 574 of methods_prompt.py
- Comment states it matches hermes_cli.bang_shell.DEFAULT_TIMEOUT
- Search pattern was "_BANG_EXEC_TIMEOUT\\|bang_command ="; only the timeout constant matched
- bang_command = had no matching lines in the file

## Concepts
- bang shell timeout
- constant definition
- grep search

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 3 · Confidence: 1_
