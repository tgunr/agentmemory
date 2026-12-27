---
type: FileRead
title: Read cli.py quick-command placeholder substitution logic
description: Reading lines 12337-12361 of /Users/davec/.hermes/hermes-agent/cli.py (file is 21469 lines, 1000802 bytes)
resource: agentmemory://observation/obs_mt4j1o7p_d143aca52ca7
tags: ["quick_commands", "placeholder substitution $1 $@", "shlex.quote", "shell quoting edge cases", "CLI argument handling", "fileread"]
timestamp: 2026-08-22T15:22:33.298248+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

A read of cli.py revealed the implementation of quick-command argument substitution, where user-supplied arguments are inserted into an executable command string. The quoting strategy is important for correctness of shell commands with placeholder configs. This is routine exploratory context about the agent CLI's command handling.

## Facts
- Code handles quick_commands expansion: replaces $1 / $@ placeholders in exec_cmd with the user's arguments.
- Quoted forms ("$1", "$@", '$1', '$@') are replaced first, because shlex.quote() produces single-quoted output that must not be nested inside double quotes where single quotes would become literal characters.
- Fallback replaces bare $1 and $@ when the config has no quotes around them.
- user_args is derived as cmd_original[len(base_cmd):].strip(), and only substituted if non-empty.
- shell=True is commented as intentional since quick_commands are user-defined.

## Concepts
- quick_commands
- placeholder substitution $1 $@
- shlex.quote
- shell quoting edge cases
- CLI argument handling

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 3 · Confidence: 1_
