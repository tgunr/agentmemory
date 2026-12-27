---
type: Search
title: Found 7 function definitions in bang_shell.py
description: Searched for top-level and indented def statements in hermes_cli/bang_shell.py
resource: agentmemory://observation/obs_mumzsegl_30c076bf3156
tags: ["function discovery", "Python def search", "bang shell commands", "search"]
timestamp: 2026-09-29T18:10:47.731153+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 2
confidence: 1
---
# Summary

An execute_code call ran search_files on bang_shell.py to enumerate all function definitions. The result maps each match to its file path and line number, providing a surface-level API inventory of the bang shell command module.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py
- 7 function definitions matched the regex ^def |^    def
- is_bang_command(text: Optional[str]) -> bool at line 23
- parse_bang_command(text: str) -> str at line 32
- bang_shell_enabled() -> bool at line 41
- resolve_bang_cwd(session_key: Optional[str] = None) -> Optional[str] at line 58
- check_bang_approval(command: str) -> dict at line 71
- _bang_env() -> dict at line 89
- run_bang_command(command: str, *, cwd: Optional[str] = None, timeout: int = DEFAULT_TIMEOUT, writer=None) -> int at line 100

## Concepts
- function discovery
- Python def search
- bang shell commands

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 2 · Confidence: 1_
