---
type: CommandRun
title: Inspect threshold handling in config and context compressor
description: Terminal grep and sed output for threshold/token budget code
resource: agentmemory://observation/obs_muqhy30t_140be42c5bf8
tags: ["context compression", "threshold tokens", "tail token budget", "lean mode", "commandrun"]
timestamp: 2026-10-02T05:02:24.458584+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

The command inspected threshold-related configuration display and compressor guard code. It revealed how threshold tokens and tail token budgets are resolved and cached, including lean-mode tail clamping.

## Facts
- grep hermes_cli/config.py returned line 3071 printing Threshold from compression threshold default 0.50.
- grep returned line 3072 reading threshold_tokens and line 3078 printing Target ratio from compression target_ratio default 0.20.
- sed agent/context_compressor.py showed threshold_tokens property resolving context_length before computing threshold tokens and applying a cap.
- The same excerpt showed tail_token_budget lean mode using LEAN_TAIL_FLOOR_TOKENS, LEAN_TAIL_CAP_TOKENS, and 2.5% of context, otherwise threshold_tokens multiplied by summary_target_ratio, then capped by TAIL_MAX_CONTEXT_FRACTION.

## Concepts
- context compression
- threshold tokens
- tail token budget
- lean mode

## Files
- `hermes_cli/config.py`
- `agent/context_compressor.py`

_Importance: 4 · Confidence: 1_
