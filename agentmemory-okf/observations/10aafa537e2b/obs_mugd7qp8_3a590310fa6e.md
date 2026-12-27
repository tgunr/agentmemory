---
type: CommandRun
title: KW_ONLY usage found in agent/moa_loop.py
description: grep search for KW_ONLY/kw_only in hermes-agent codebase
resource: agentmemory://observation/obs_mugd7qp8_3a590310fa6e
tags: ["Python dataclasses", "KW_ONLY keyword-only fields", "commandrun"]
timestamp: 2026-09-25T02:52:15.208193+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

The agent ran a grep command to find KW_ONLY usage in ~/.hermes/hermes-agent/agent/moa_loop.py. It found two matches: the import from dataclasses on line 19 and the KW_ONLY field marker on line 169, indicating keyword-only argument support is used in a dataclass definition.

## Facts
- Line 19: `from dataclasses import KW_ONLY, dataclass, replace`
- Line 169: `_: KW_ONLY` marks a keyword-only separator in a dataclass
- Command exit code: 0, no errors

## Concepts
- Python dataclasses
- KW_ONLY keyword-only fields

## Files
- `~/.hermes/hermes-agent/agent/moa_loop.py`

_Importance: 3 · Confidence: 1_
