---
type: Search
title: Found _substitute_quick_command_args usage in TUI gateway
description: Search results in /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mtf2jwum_d4dda13d6001
tags: ["quick command argument substitution", "shell quoting $1 $@", "credential leakage prevention via sanitized env", "sustitución de argumentos de comandos rápidos", "search"]
timestamp: 2026-08-30T00:26:18.763553+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

Search located the _substitute_quick_command_args function definition and its usage site in the TUI gateway's methods_tools.py. The function handles shell argument substitution ($1/$@) for quick commands, and is called within subprocess.run for exec-type commands with a sanitized environment to prevent API key leakage from the TUI server process.

## Facts
- Function _substitute_quick_command_args defined at line 14 in methods_tools.py
- Replaces $1 (whole arg as one argument) and $@ (each word as its own argument) in quick command strings
- Used at lines 512-513 in subprocess.run for exec-type quick commands with shell=True
- Sanitized env (build_subprocess_env) used to prevent credential leakage since TUI server process contains all API keys in os.environ
- UTF-8 with lossy decode used to prevent crashes on locale-mismatched Windows (#53137)

## Concepts
- quick command argument substitution
- shell quoting $1 $@
- credential leakage prevention via sanitized env
- sustitución de argumentos de comandos rápidos

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
