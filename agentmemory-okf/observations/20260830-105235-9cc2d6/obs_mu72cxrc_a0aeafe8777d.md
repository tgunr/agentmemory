---
type: FileRead
title: hermes-slash-command-dispatch skill viewed — internal error diagnosis
description: references/internal-error.md
resource: agentmemory://observation/obs_mu72cxrc_a0aeafe8777d
tags: ["command.dispatch handler", "slash command dispatch", "internal error diagnosis", "subprocess timeout", "shlex.split", "quick command substitution", "fileread"]
timestamp: 2026-09-18T14:38:26.264825+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-slash-command-dispatch skill documentation which details four confirmed bugs in the command.dispatch handler causing bare "internal error" messages. The issues include a missing name binding in rebound server globals, an unhandled subprocess timeout, strict shlex.split quote parsing failures, and a substitution helper that is implemented but never invoked, resulting in empty argv and "No prompt argument" errors for quick commands.

## Facts
- Skill "hermes-slash-command-dispatch" documents bare "internal error" from desktop slash box slash commands
- Root cause: command.dispatch handler in tui_gateway/methods_tools.py (type: exec branch) surfaces uncaught child subprocess exceptions as bare JSON-RPC errors
- Bug A: NameError '_substitute_quick_command_args' not defined because handler runs in server.py globals where the module-local helper is absent
- Bug B: subprocess.run(timeout=30) has no try/except; cold Ollama model load can exceed 30s and TimeoutExpired escapes
- Bug C: ValueError: No closing quotation from shlex.split(arg) in posix mode when user prompt has unbalanced quotes
- Bug D: _substitute_quick_command_args defined but never called from _dispatch_quick, so $1/$@ expand to nothing and child receives empty argv
- Symptom of Bug D: "/classify error: No prompt argument" and same on /optimize and other $1-using quick commands

## Concepts
- command.dispatch handler
- slash command dispatch
- internal error diagnosis
- subprocess timeout
- shlex.split
- quick command substitution

## Files
- `references/internal-error.md`

_Importance: 5 · Confidence: 1_
