---
type: CommandRun
title: Verified quick-command argument substitution handles unbalanced quotes
description: Executed a Python repro/test in tui_gateway.methods_tools
resource: agentmemory://observation/obs_mtfbb3pz_f56a565e06cb
tags: ["shell argument quoting", "quick command substitution", "commandrun"]
timestamp: 2026-08-30T04:31:24.307935+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

A Python check verified that quick-command argument substitution no longer fails on prompts containing an unbalanced quote. The function produced valid single-quoted shell arguments for unbalanced, normal, and balanced-quote inputs.

## Facts
- Imported and reloaded /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Tested _substitute_quick_command_args with an unbalanced double quote: 'he said "that was quick'
- Substitution completed without raising and wrapped the argument in single quotes
- Normal prompt and balanced-quote prompt substitutions also succeeded

## Concepts
- shell argument quoting
- quick command substitution

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
