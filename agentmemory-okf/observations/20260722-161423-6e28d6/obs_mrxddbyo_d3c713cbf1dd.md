---
type: CommandRun
title: Grep finds command and skill handler files in API
description: Searched hermes-webui/api for slash_command, handle_command, quick_command, run_skill patterns
resource: agentmemory://observation/obs_mrxddbyo_d3c713cbf1dd
tags: ["slash command handling", "skill execution", "API route handling", "Python code search", "commandrun"]
timestamp: 2026-07-23T10:29:34.029900+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 4
confidence: 1
---
# Summary

A terminal grep command was run to locate Python files in the hermes-webui API directory that implement command or skill handling. The search identified commands.py and routes.py as the files containing slash command, quick command, or run_skill logic, which are likely the core files for command processing in the application.

## Facts
- Command searched /Users/davec/hermes-webui/api for Python files containing slash_command, handle_command, quick_command, or run_skill
- __pycache__ directories were excluded from the search
- Two matching files were found: commands.py and routes.py
- Exit code was 0, indicating successful execution

## Concepts
- slash command handling
- skill execution
- API route handling
- Python code search

## Files
- `/Users/davec/hermes-webui/api/commands.py`
- `/Users/davec/hermes-webui/api/routes.py`

_Importance: 4 · Confidence: 1_
