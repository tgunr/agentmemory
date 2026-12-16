---
type: CommandRun
title: List Hermes MoA Presets
description: Checking available Mixture of Agents configurations
resource: agentmemory://observation/obs_mtk5nght_94bdba343213
tags: ["Mixture of Agents (MoA)", "Model Aggregation", "LLM Orchestration", "hermes moa", "commandrun"]
timestamp: 2026-09-02T13:51:53.918558+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 3
confidence: 1
---
# Summary

The user executed 'hermes moa list' to inspect the Mixture of Agents configuration presets. This provides visibility into the model orchestration setups available for different cost/performance profiles.

## Facts
- Available presets: 'default', 'free-mix', and 'all-free-cloud'
- 'default' uses gpt-5.5 and deepseek-v4-pro with claude-opus-4.8 as aggregator
- 'free-mix' uses 8 different free reference models with laguna-s-2.1 as aggregator
- Active preset in current config is 'off'

## Concepts
- Mixture of Agents (MoA)
- Model Aggregation
- LLM Orchestration
- hermes moa

_Importance: 3 · Confidence: 1_
