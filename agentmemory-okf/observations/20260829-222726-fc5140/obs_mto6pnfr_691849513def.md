---
type: FileRead
title: Skill view: hermes-slash-command-dispatch
description: references/internal-error.md — diagnosis of bare "internal error" from desktop slash box
resource: agentmemory://observation/obs_mto6pnfr_691849513def
tags: ["command.dispatch handler", "tui_gateway methods_tools.py", "subprocess TimeoutExpired", "hermes slash command dispatch", "fileread"]
timestamp: 2026-09-05T09:32:40.546168+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 6
confidence: 1
---
# Summary

Viewed the hermes-slash-command-dispatch skill document explaining why the desktop slash box shows a bare "internal error" for slash commands. The document identifies two bugs in the command.dispatch handler: a missing module-local helper import (NameError) and an uncaught subprocess.TimeoutExpired on cold Ollama model loads. It includes reproduction steps, fixes, and restart requirements for the gateway process.

## Facts
- Skill name: hermes-slash-command-dispatch; file: references/internal-error.md
- Bare "internal error" comes from gateway command.dispatch handler (tui_gateway/methods_tools.py, type: exec branch) surfacing uncaught child subprocess exceptions as JSON-RPC errors
- Bug A: NameError '_substitute_quick_command_args' not defined because handler runs in server.py globals where the module-local helper name is absent after rebinding at install time
- Bug B: subprocess.run(timeout=30) with no try/except; build_subprocess_env() strips OLLAMA_HOST/OLLAMA_ORIGINS; cold Ollama model load can exceed 30s, letting TimeoutExpired escape as bare internal error
- Fix B wraps subprocess.run with timeout raised to 120s and catches TimeoutExpired (error 4019) and generic Exception (error 4020)
- Patched methods_tools.py only takes effect after gateway restart via launchctl kickstart of ai.hermes.gateway

## Concepts
- command.dispatch handler
- tui_gateway methods_tools.py
- subprocess TimeoutExpired
- hermes slash command dispatch

## Files
- `references/internal-error.md`

_Importance: 6 · Confidence: 1_
