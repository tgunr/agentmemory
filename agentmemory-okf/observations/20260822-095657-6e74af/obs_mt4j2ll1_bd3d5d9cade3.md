---
type: file_edit
title: Gateway run.py: expand $@ into separately quoted arguments
description: Updated command-argument substitution so $1 keeps the full prompt while $@ splits it into argv words.
resource: agentmemory://observation/obs_mt4j2ll1_bd3d5d9cade3
tags: ["shlex quoting", "$1/$@ shell template expansion", "gateway command execution", "argv splitting", "file_edit"]
timestamp: 2026-08-22T15:23:16.546376+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

The patch changes how gateway run.py expands shell placeholders for command arguments. It preserves $1 as one quoted prompt argument but makes $@ behave like a normal shell positional expansion, enabling subcommand-style scripts to receive multiple arguments. This improves compatibility with scripts expecting separate argv entries while retaining the previous fallback behavior.

## Facts
- Edited /Users/davec/.hermes/hermes-agent/gateway/run.py in the command-argument handling block.
- Previously, both quoted and bare "$1"/"$@" placeholders received the entire user_args value as one shlex-quoted string.
- Now "$1" and '$1' substitute the whole user_args as one argument, while "$@" and '$@' substitute each whitespace-separated word from shlex.split(user_args), individually shlex-quoted and joined with spaces.
- Bare $1 and $@ fallbacks were updated to use the same whole-prompt and per-word substitution respectively.
- Patch succeeded and lint status was ok.

## Concepts
- shlex quoting
- $1/$@ shell template expansion
- gateway command execution
- argv splitting

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_
