---
type: CommandRun
title: Inspect Mixture of Agents presets and active config
description: Ran hermes moa list to show MOAs presets, models, aggregators, and billing note
resource: agentmemory://observation/obs_muuvd7a9_d872d6a53bec
tags: ["Mixture of Agents", "model routing", "presets", "aggregator model", "cost billing", "free models", "hermes CLI", "commandrun"]
timestamp: 2026-10-05T06:29:09.535271+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

The command ran successfully and displayed Mixture of Agents presets with their reference models and aggregators. The active MOAs configuration is off, while the default preset is free-mix. Preset details matter because the aggregator runs every step and carries most cost, and some presets route billing through OpenRouter rather than KiloCode.

## Facts
- Command exited with code 0 and listed Mixture of Agents presets.
- Active in config is shown as off.
- Default preset is free-mix.
- Default preset reference models are openai-codex:gpt-5.5 and openrouter:deepseek/deepseek-v4-pro.
- Default preset aggregator is openrouter:anthropic/claude-opus-4.8; it is the acting model and runs every step while carrying almost all cost.
- The output notes the aggregator is on OpenRouter, so the whole tool loop will be billed there rather than to KiloCode.
- Preset all-free-cloud reference models are nous:tencent/hy3:free and kilocode:poolside/laguna-s-2.1:free; its aggregator is kilocode:stepfun/step-3.7-flash:free, the acting model that runs every step and carries almost all cost.
- Preset free-mix reference models are nous:stepfun/step-3.7-flash:free, nous:meituan/longcat-2.5-preview:free, and kilocode:kilo-auto/free; its aggregator is kilocode:kilo-auto/free, the acting model that runs every step and carries almost all cost.

## Concepts
- Mixture of Agents
- model routing
- presets
- aggregator model
- cost billing
- free models
- hermes CLI

_Importance: 4 · Confidence: 1_
