---
type: CommandRun
title: Confirmed bare subprocess.run lets TimeoutExpired escape as internal error
description: Probe of handler env sanitization and timeout handling at hermes_cli line 517
resource: agentmemory://observation/obs_mtfax2sb_54bb4ad60e27
tags: ["subprocess timeout handling", "env sanitization", "OLLAMA_HOST", "unhandled exception", "commandrun"]
timestamp: 2026-08-30T04:20:29.911649+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 7
confidence: 1
---
# Summary

A code probe confirmed two defects: the sanitized subprocess env drops OLLAMA_HOST and OLLAMA_ORIGINS so child processes cannot reach Ollama (causing hangs), and the handler's subprocess.run at line 517 has no try/except, so TimeoutExpired on slow or cold runs escapes as an 'internal error'. This explains intermittent failures classified as internal errors rather than timeout handling.

## Facts
- OLLAMA_HOST is False in the sanitized env from build_subprocess_env()
- OLLAMA_ORIGINS is False in the sanitized env
- real os.environ OLLAMA_HOST is unset
- Forcing a 0.001s timeout raised subprocess.TimeoutExpired, confirming it is uncaught
- handler's subprocess.run at line 517 is bare; only build_subprocess_env/redact are wrapped
- uncaught TimeoutExpired surfaces as an 'internal error' instead of graceful handling

## Concepts
- subprocess timeout handling
- env sanitization
- OLLAMA_HOST
- unhandled exception

## Files
- `/Users/davec/.hermes/hermes-agent`
- `tools.environments.local`
- `hermes_cli._subprocess_compat`
- `tui_gateway.methods_tools`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 7 · Confidence: 1_
