---
type: FileRead
title: Read command dispatch and quick command execution in methods_tools.py
description: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py lines 840-910
resource: agentmemory://observation/obs_mto4lboj_8b1fb86ec391
tags: ["command dispatch handler", "quick command execution", "subprocess environment sanitization", "output redaction", "merge conflict marker", "fileread"]
timestamp: 2026-09-05T08:33:19.393703+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 5
confidence: 1
---
# Summary

Read lines 840-910 of methods_tools.py showing the slash command builtins registry and the command.dispatch method handler. The handler executes quick commands as subprocesses with credential-sanitized environments, bounded timeouts, UTF-8-safe decoding, and output redaction. An unresolved merge conflict marker is present at line 853.

## Facts
- _SLASH_BUILTINS dict maps slash command names (queue, learn, plan, moa, focus, loop, undo, compress, etc.) to handler functions
- @method("command.dispatch") handler resolves command name, loads quick_commands from config, and executes exec-type quick commands via subprocess with sanitized environment
- Environment is sanitized using build_subprocess_env from tools.environments.local to prevent credential leakage since the TUI server process holds all API keys in os.environ
- Subprocess uses UTF-8 with lossy error replacement (errors="replace"), 120s timeout, stdin=DEVNULL, and windows_hide_flags() creationflags (#53137)
- Output is truncated to 4000 chars and passed through agent.redact.redact_sensitive_text before returning
- TimeoutExpired returns error 4019 with diagnostic; other exceptions return error 4020 to avoid 500ing the handler
- A merge conflict marker <<<<<<< HEAD appears at line 853, indicating unresolved merge state in the file

## Concepts
- command dispatch handler
- quick command execution
- subprocess environment sanitization
- output redaction
- merge conflict marker

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
