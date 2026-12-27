---
type: CommandRun
title: Inspect threshold and clamping logic in context_compressor.py
description: grep for _base_threshold_percent, threshold_percent, and clamp references
resource: agentmemory://observation/obs_muqhy54o_0d96a29cf888
tags: ["context compression", "threshold clamping", "lean mode", "commandrun"]
timestamp: 2026-10-02T05:02:27.191044+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 2
confidence: 1
---
# Summary

The grep located the main threshold and clamping paths in the context compressor. It shows base thresholds are resolved per model/provider, effective thresholds are derived from resolved context length, and multiple clamps protect tail cuts, head cuts, and token caps.

## Facts
- Command ran in ~/.hermes/hermes-agent and searched agent/context_compressor.py.
- Matched references include threshold resolution at line 2711, effective threshold calculation at line 2088, and trigger derivation at line 2579.
- Clamping-related references include a 2.5% context-window floor comment at line 942, threshold_tokens cap handling at lines 2554 and 2632, and tail/head cut defensive clamps at lines 4387 and 4631.
- Lean mode is distinguished from legacy mode around line 2702.

## Concepts
- context compression
- threshold clamping
- lean mode

## Files
- `~/.hermes/hermes-agent/agent/context_compressor.py`

_Importance: 2 · Confidence: 1_
