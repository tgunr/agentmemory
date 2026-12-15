---
type: CommandRun
title: Inspect Hermes MOA configuration
description: Parsing /Users/davec/.hermes/config.yaml for model presets
resource: agentmemory://observation/obs_mtk4rqt7_ed0ba4bde1e9
tags: ["Mixture-of-Agents (MOA)", "model aggregator", "YAML configuration", "model presets", "commandrun"]
timestamp: 2026-09-02T13:27:14.296443+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 5
confidence: 1
---
# Summary

A python script was executed to parse the Hermes YAML configuration. This revealed the current Mixture-of-Agents (MOA) settings, including active presets, their reference models, and the aggregator model being used.

## Facts
- Default preset is 'free-mix'
- 'free-mix' preset is enabled and uses aggregator 'ollama-launch qwen3:14b'
- 'free-mix' references models: tencent/hy3:free, kilo-auto/free, and step-3.7-flash:free
- 'all-free-cloud' preset is disabled
- Reference max tokens for both presets is 600

## Concepts
- Mixture-of-Agents (MOA)
- model aggregator
- YAML configuration
- model presets

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
