---
type: CommandRun
title: Inspected kilo.jsonc model/compaction routing config
description: Grep in ~/.config/kilo/kilo.jsonc for satgeze/maya1 and model lines 665-680; confirmed Kilo CLI 7.3.41
resource: agentmemory://observation/obs_mxk15tvi_7c8ab2178ecd
tags: ["Kilo CLI configuration", "compaction model", "small_model routing", "LLM finish_reason length truncation", "commandrun"]
timestamp: 2026-12-12T06:25:02.334789+00:00
source: agentmemory
session_id: local-bfcf2f1306cbc65a0b5400b45e32b6b84fab5a90dcbf640a80db9681cb7db9f4
importance: 5
confidence: 1
---
# Summary

The agent inspected the Kilo CLI configuration to verify model routing and search for a "maya1"/typo'd provider entry. The output confirms the pinned main model, compaction model, small model, and commit-message prompt settings. This matters because misrouting of image requests previously broke turns via empty-length completions.

## Facts
- Config file ~/.config/kilo/kilo.jsonc lines 263-264 define "satgeze/gemma4-12b-uncensored-1.5m:latest" (provider string likely misspelled "satgeze").
- Main pinned model is "kilo/anthropic/claude-sonnet-5.5"; comment notes kilo-auto/efficient previously routed image requests to openai/gpt-6-luna, which returned empty finish_reason=length (0 tokens) and killed the turn.
- Compaction model is "kilo/kilo-auto/efficient" (Kilo-recommended; on-device apple-fm ~4K context too small for transcripts).
- small_model is "kilo/kilo-auto/small".
- commit_message prompt set: one line, under 72 chars, imperative mood, no backticks, no scope prefix, output only the message text.
- Kilo binary at /Users/davec/.hermes/node/bin/kilo, version 7.3.41; command exited 0 with no error.

## Concepts
- Kilo CLI configuration
- compaction model
- small_model routing
- LLM finish_reason length truncation

## Files
- `~/.config/kilo/kilo.jsonc`

_Importance: 5 · Confidence: 1_
