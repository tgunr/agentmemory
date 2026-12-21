---
type: CommandRun
title: Memory add rejected: Hermes gateway process must not be killed
description: post_tool_call hook on memory.add; memory store full at 3,831/4,096 chars
resource: agentmemory://observation/obs_mta5tza2_ba117f1bb897
tags: ["Hermes gateway", "agent runtime", "process protection", "memory store consolidation", "commandrun"]
timestamp: 2026-08-26T13:59:16.439997+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

Attempted to store a warning that the live Hermes gateway on mini.local is the agent runtime (python3.13 -m tui_gateway.entry, PID ~31753) and must not be killed, but the memory store is full at 3,831/4,096 chars. The add was rejected; entries must be consolidated via replace/remove before retrying.

## Facts
- Live Hermes gateway on mini.local runs as `/opt/homebrew/Caskroom/miniconda/base/bin/python3.13 -m tui_gateway.entry` (PID ~31753, 537MB+ RSS)
- It is the agent runtime and must NOT be killed for memory freeing; do not kill conda/python processes matching `tui_gateway` or `hermes`
- Memory store at 3,831/4,096 chars; adding the 283-char entry would exceed the limit
- System instructs to consolidate via `replace` or `remove` stale entries before retrying `add`

## Concepts
- Hermes gateway
- agent runtime
- process protection
- memory store consolidation

## Files
- `/opt/homebrew/Caskroom/miniconda/base/bin/python3.13`
- `~/.hermes`

_Importance: 5 · Confidence: 1_
