---
type: CommandRun
title: Inspect status bar context token and rendering code
description: sed line-range read of hermes_cli/cli_status_bar_mixin.py
resource: agentmemory://observation/obs_mvw8bh65_5940ffeec878
tags: ["CLI status bar rendering", "Context token estimation and anchoring", "Cache hit ratio tracking", "commandrun"]
timestamp: 2026-10-31T09:59:12.555586+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 5
confidence: 1
---
# Summary

The agent ran sed to inspect two regions of hermes_cli/cli_status_bar_mixin.py: context token estimation/anchoring logic and status bar segment rendering. The code shows how context tokens are clamped, anchored against turn base usage for reasoning models, and displayed with estimated markers and cache-hit ratio tracking.

## Facts
- Lines 300-350 clamp last_prompt_tokens with max(0, ...) to avoid rendering the -1 sentinel after compression
- Usage anchoring imports agent.usage_anchor.anchored_context_tokens to prevent reasoning model turn-boundary sawtooth
- context_estimated flag is set when context_display_source is not provider_usage or when delta messages exist after the turn anchor
- Cache-hit ratio is computed since baseline reset using cache_read / prompt_tokens per CanonicalUsage
- Lines 1040-1075 render model segment with ☤ glyph and context percent, prefixing ~ when context is estimated
- Narrow bars (<52 width) show duration before context; wider bars (>=76 width) show context percentage
- Context pin status comes from agent.context_pin.is_context_pinned using context_length and _config_context_length
- Snapshot includes compression_count and context_percent clamped to 0-100

## Concepts
- CLI status bar rendering
- Context token estimation and anchoring
- Cache hit ratio tracking

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_status_bar_mixin.py`

_Importance: 5 · Confidence: 1_
