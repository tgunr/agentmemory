---
type: file_edit
title: Documented third exec crash: unbalanced quote in shlex.split
description: Patch to hermes-slash-command-dispatch/SKILL.md adding crash case (C) with fix code pattern
resource: agentmemory://observation/obs_mtfznj02_091cf4f67e79
tags: ["shlex.split posix strict mode unbalanced quote", "shlex.quote re-quoting tokens", "TUI gateway command.dispatch exec handler", "launchctl kickstart ai.hermes.gateway hot reload", "Ollama cold start timeout", "slash command dispatch skill documentation", "file_edit"]
timestamp: 2026-08-30T15:52:54.766007+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 7
confidence: 1
---
# Summary

The skill documentation was expanded to record a third confirmed crash in the type: exec branch of command.dispatch, adding an unbalanced-quote ValueError from shlex.split plus a concrete try/except fix pattern. This matters because slash commands run from the desktop can fail silently as a bare "internal error" while working fine in a terminal, and the gateway must be restarted via launchctl rather than killed.

## Facts
- Skill file updated: /Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md, expanding the "Bare internal error from the slash box" bullet from two crashes to three.
- Crash (A): NameError: '_substitute_quick_command_args' is not defined — handler rebound onto server.py globals, so import the helper explicitly inside the handler.
- Crash (B): subprocess.TimeoutExpired — subprocess.run(..., timeout=30) lacked try/except and cold Ollama model load exceeded 30s; fixed by wrapping and raising timeout to 120s (patch applied 2026-08-29).
- Crash (C): ValueError: No closing quotation from shlex.split(arg) inside _substitute_quick_command_args when the user prompt contains an unbalanced quote, e.g. /optimize he said "that was quick; shlex.split is strict in posix mode.
- Fix for (C): wrap shlex.split in try/except ValueError and fall back to [arg] (one token, so $@ behaves like $1), then re-quote each word with shlex.quote.
- Symptom to user: "/optimize·error: quick command failed to run: ValueError: No closing quotation".
- Reproduction command: import tui_gateway.server as server; server._methods["command.dispatch"](12345, {"name":"<cmd>","arg":"<prompt>","session_id":""}).
- The gateway is long-running; a patched methods_tools.py needs a launchctl kickstart of ai.hermes.gateway — do not kill the gateway yourself. See references/internal-error.md.

## Concepts
- shlex.split posix strict mode unbalanced quote
- shlex.quote re-quoting tokens
- TUI gateway command.dispatch exec handler
- launchctl kickstart ai.hermes.gateway hot reload
- Ollama cold start timeout
- slash command dispatch skill documentation

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`
- `tui_gateway/methods_tools.py`
- `references/internal-error.md`

_Importance: 7 · Confidence: 1_
