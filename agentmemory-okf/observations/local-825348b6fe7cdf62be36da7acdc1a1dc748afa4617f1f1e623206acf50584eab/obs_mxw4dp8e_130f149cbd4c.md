---
type: CommandRun
title: Grep located PER_MINUTE and PRICES pricing constants in live module
description: Ran in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxw4dp8e_130f149cbd4c
tags: ["pricing configuration", "PER_MINUTE", "PRICES", "live backend cost calculation", "commandrun"]
timestamp: 2026-12-20T17:28:22.526768+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal search for pricing-related constants found that PRICES and PER_MINUTE are defined in src/freefall/live/base.py, re-exported via src/freefall/live/__init__.py, and used by agent.py for live session cost calculation and by bench_live.py for benchmark model pricing lookups. This surfaces the pricing configuration layer of the freefall live backend.

## Facts
- Command: grep -rn "PER_MINUTE\|PRICES" src/freefall --include=*.py | head -20
- PRICES dict defined at src/freefall/live/base.py:18
- PER_MINUTE dict defined at src/freefall/live/base.py:33 with {"gemini-live-duplex-1": 0.105}
- PRICES and PER_MINUTE exported from src/freefall/live/__init__.py lines 10, 20-21
- src/freefall/live/agent.py:813 computes cost_usd using PER_MINUTE.get(self.backend.model, 0.0)
- src/freefall/bench_live.py lines 398, 400, 414, 416 import PRICES/PER_MINUTE for benchmark pricing lookups
- Exit code 0, no error

## Concepts
- pricing configuration
- PER_MINUTE
- PRICES
- live backend cost calculation

## Files
- `src/freefall/live/base.py`
- `src/freefall/live/__init__.py`
- `src/freefall/live/agent.py`
- `src/freefall/bench_live.py`

_Importance: 4 · Confidence: 1_
