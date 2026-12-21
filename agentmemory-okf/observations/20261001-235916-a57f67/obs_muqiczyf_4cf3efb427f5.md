---
type: CommandRun
title: Inspected context compressor threshold and tail budget
description: Read agent/context_compressor.py compaction threshold and tail budget code
resource: agentmemory://observation/obs_muqiczyf_4cf3efb427f5
tags: ["context compression", "token budget", "auto-compression", "effective input window", "max_tokens reservation", "lean tail mode", "summary token ceiling", "commandrun"]
timestamp: 2026-10-02T05:14:00.325110+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

Inspected the Hermes agent context_compressor.py to understand compaction trigger calculation and tail/summary budget resets. The logic derives the threshold from the effective input window after reserving output tokens, caps the minimum floor at 85 percent for small windows, and recomputes budgets when context or model changes.

## Facts
- Command ran from /Users/davec/.hermes/hermes-agent and inspected agent/context_compressor.py lines 2657-2680 plus grep for _apply_threshold_tokens_cap.
- _compute_threshold_tokens uses ContextCompressor._effective_input_window(context_length, max_tokens), computes pct_value as int(effective_window * threshold_percent), floors at MINIMUM_CONTEXT_LENGTH, and caps at 85 percent when the floor binds so small windows can still fire.
- Docstring explains the provider reserves max_tokens output inside the same window, so usable input budget is context_length - max_tokens; max_tokens=None assumes no reservation, and a large max_tokens can let a session hit a provider 400 before compaction fires (#43547).
- The threshold code notes degenerate windows for models at or below MINIMUM_CONTEXT_LENGTH, such as a 64K local model, where the floor can make the threshold equal the entire window and prevent auto-compression (#14690).
- The threshold_tokens getter calls _apply_threshold_tokens_cap before returning _threshold_tokens, and its setter simply assigns _threshold_tokens.
- The tail_token_budget property lazily computes lean-mode budget as max(LEAN_TAIL_FLOOR_TOKENS, min(LEAN_TAIL_CAP_TOKENS, int(self.context_length * 0.025))), with the summary carrying continuity.
- Around lines 2581-2586, after applying the threshold cap, the code resets _tail_token_budget to None and eagerly recomputes it, sets max_summary_tokens to min(int(context_length * 0.05), _SUMMARY_TOKENS_CEILING), and clears old usage so it cannot price a new model.

## Concepts
- context compression
- token budget
- auto-compression
- effective input window
- max_tokens reservation
- lean tail mode
- summary token ceiling

## Files
- `/Users/davec/.hermes/hermes-agent/agent/context_compressor.py`

_Importance: 4 · Confidence: 1_
