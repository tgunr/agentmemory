---
type: CommandRun
title: Inspect context compressor thresholds and constructor
description: Grepped agent/context_compressor.py and read lines 2680-2700
resource: agentmemory://observation/obs_muqid309_c7d420c17c2e
tags: ["context compression", "token threshold", "context window", "summarization", "commandrun"]
timestamp: 2026-10-02T05:14:04.279184+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

The command inspected the Hermes agent context compressor to locate token threshold constants and understand trigger and constructor behavior. This matters for debugging or tuning context overflow and summarization limits.

## Facts
- The grep found _SUMMARY_TOKENS_CEILING = 10_000 at line 846 in agent/context_compressor.py; no MINIMUM_CONTEXT_LENGTH match was shown.
- The sed output shows trigger logic caps the floored context threshold at 85% when that term is binding, while an explicit threshold_percent above 85% is treated as user intent and not capped.
- It also notes near-minimum windows can otherwise trigger at about 98%, and providers such as ollama that silently clip over-window prompts may never raise the overflow backstop, which can wedge the session.
- If the floored threshold is at or above effective_window, the method returns max(1, min(trigger_cap, effective_window - 1)).
- ContextCompressor.__init__ defaults include threshold_percent=0.50, protect_first_n=3, protect_last_n=20, summary_target_ratio=0.20, config_context_length=None, max_tokens=None, model_thresholds=None, threshold_tokens_cap=None, proactive_prune_tokens=0, proactive_prune_min_result_chars=8000, proactive_prune_min_reclaim_tokens=4096, min_tail_user_messages=1, and tail_mode='lean'.
- Other constructor parameters include quiet_mode, summary_model_override, base_url, provider, api_mode, abort_on_summary_failure, and custom_providers.

## Concepts
- context compression
- token threshold
- context window
- summarization

## Files
- `~/.hermes/hermes-agent/agent/context_compressor.py`

_Importance: 3 · Confidence: 1_
