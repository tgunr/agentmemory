---
type: CommandRun
title: Realtime model per-minute cost comparison script
description: Python heredoc run in /Users/davec/Work/freefall to compare live model pricing
resource: agentmemory://observation/obs_mxw4ef0g_3ff32847456b
tags: ["model pricing comparison", "realtime AI inference cost", "freefall.live.base PRICES", "per-minute cost calculation", "commandrun"]
timestamp: 2026-12-20T17:28:55.936347+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A Python heredoc was executed in the freefall repository to compare per-minute inference costs across four realtime multimodal models. The script used pricing constants from src/freefall/live/base.py and showed qwen3.8-omni-flash-realtime as the cheapest at $0.0058/min and gpt-realtime-2.1 as the most expensive at $0.1161/min. The command completed successfully with exit code 0 and was auto-approved under a previously saved 'always' approval rule.

## Facts
- Command executed in /Users/davec/Work/freefall with PYTHONPATH=. using .venv/bin/python
- Script imported PRICES and PER_MINUTE from freefall.live.base
- Compared 4 models: gemini-live-1, gpt-realtime-2.1, gpt-realtime-2.1-mini, qwen3.8-omni-flash-realtime
- qwen3.8-omni-flash-realtime cheapest at $0.0058/min; gpt-realtime-2.1 most expensive at $0.1161/min; gemini-live-1 at $0.0242/min; gpt-realtime-2.1-mini at $0.0304/min
- Printed per-1M-token prices from src/freefall/live/base.py for 5 models including gemini-live-duplex-1
- Exit code 0, duration 1416ms, auto-approved via a previously saved 'always' approval rule for script execution via heredoc

## Concepts
- model pricing comparison
- realtime AI inference cost
- freefall.live.base PRICES
- per-minute cost calculation

## Files
- `src/freefall/live/base.py`
- `/Users/davec/Work/freefall`

_Importance: 4 · Confidence: 1_
