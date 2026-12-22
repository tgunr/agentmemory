---
type: Search
title: Found bang shell command implementations across codebase
description: search_files for bang_shell|is_bang_command in ~/.hermes/hermes-agent/*.py
resource: agentmemory://observation/obs_mufm0w2b_6360bd2f5074
tags: ["bang shell command", "is_bang_command", "gateway shell mode", "CLI-only bang command", "search"]
timestamp: 2026-09-24T14:11:05.935818+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 5
confidence: 1
---
# Summary

Searched the Hermes agent codebase for bang shell command patterns and found implementations in both the CLI and gateway layers, plus a mock in evals. The feature allows !-prefixed commands to execute shell commands directly without consuming model turns, with separate paths for CLI (zero-token, local-only) and gateway (WebUI/Telegram/Discord/JSON-RPC) surfaces that return output as plain text.

## Facts
- 225 total matches found; results truncated at 50
- evals/completion_backlog_probe.py mocks cli.handle_bang_shell = lambda _text: False
- gateway/bang_shell.py implements is_bang_command(text) for non-CLI surfaces (WebUI, Telegram, Discord, JSON-RPC)
- hermes_cli/bang_shell.py implements is_bang_command(text) for interactive CLI only
- Both files define DEFAULT_TIMEOUT = 120
- Gateway bang shell returns merged shell output as plain text with no model turn consumed
- CLI bang shell runs in session working directory, costs zero tokens, cannot perturb role alternation or prompt cache
- bang_shell_enabled() returns True only for interactive local CLI sessions
- is_bang_command only counts leading ! after surrounding whitespace; !! is literal second bang for shell history expansion

## Concepts
- bang shell command
- is_bang_command
- gateway shell mode
- CLI-only bang command

## Files
- `/Users/davec/.hermes/hermes-agent/evals/completion_backlog_probe.py`
- `/Users/davec/.hermes/hermes-agent/gateway/bang_shell.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 5 · Confidence: 1_
