---
type: FileRead
title: CLI quick command execution logic in cli.py
description: Read lines 12325-12354 of hermes-agent CLI source
resource: agentmemory://observation/obs_mt32jgei_4ea6d7259ec8
tags: ["quick commands", "shell execution with sanitized environment", "CLI command routing", "comandos rápidos", "fileread"]
timestamp: 2026-08-21T14:52:43.333881+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

Read a segment of cli.py showing how user-defined quick commands from config.yaml are executed directly in the CLI process without LLM involvement. The code substitutes command arguments into shell snippets and runs them with a sanitized environment to prevent credential leakage, since the CLI process holds all API keys.

## Facts
- File: /Users/davec/.hermes/hermes-agent/cli.py (999,932 bytes, 21,456 total lines)
- Quick commands bypass agent loop and LLM calls; checked via config "quick_commands" map
- Exec-type quick commands support $1 and $@ placeholders substituted with shlex.quote(user_args)
- Uses shell=True intentionally; env is sanitized via build_subprocess_env() from tools.environments.local
- Read was truncated at offset 12355; continues reading needed for full context

## Concepts
- quick commands
- shell execution with sanitized environment
- CLI command routing
- comandos rápidos

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
