---
type: file_write
title: Update Hermes config with Mixture of Agents (MoA) presets
description: Appending MoA configuration block to ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mtk4riae_f131114fa8f1
tags: ["Mixture of Agents", "MoA", "Model Orchestration", "Configuration Management", "file_write"]
timestamp: 2026-09-02T13:27:03.252465+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 6
confidence: 1
---
# Summary

The user appended a Mixture of Agents (MoA) configuration to the local Hermes configuration file. This enables multi-model orchestration presets for different provider/model combinations and aggregators.

## Facts
- Added 'moa' configuration block to ~/.hermes/config.yaml
- Defined 'free-mix' preset with reference models from nous (tencent/hy3:free) and kilocode (kilo-auto/free, stepfun/step-3.7-flash:free)
- 'free-mix' uses ollama-launch (qwen3:14b) as the aggregator
- Defined 'all-free-cloud' preset which is currently disabled

## Concepts
- Mixture of Agents
- MoA
- Model Orchestration
- Configuration Management

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
