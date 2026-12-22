---
type: Search
title: Hermes Agent MoA configuration reference models aggregator docs retrieved
description: web_search results for Hermes Mixture of Agents setup with free/local models
resource: agentmemory://observation/obs_mtk4ezxn_5464781752ed
tags: ["Mixture of Agents (MoA)", "reference models aggregator pattern", "config.yaml MoA presets", "hermes moa configure", "search"]
timestamp: 2026-09-02T13:17:19.589873+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 5
confidence: 1
---
# Summary

Retrieved NOUS RESEARCH Hermes Agent documentation explaining Mixture of Agents architecture and configuration. The search results detail how reference models serve as advisors whose outputs feed a single aggregator model, how to configure presets in config.yaml or via CLI/dashboard, and how to optimize latency by capping advisor token output. This is relevant for setting up MoA with free models or local Ollama instances.

## Facts
- MoA is a virtual model provider where each named preset appears as a selectable model under the `moa` provider.
- Reference models run first in parallel as advisors without tool schemas or Hermes system prompt; aggregator acts as the main model that writes the response and emits tool calls.
- Presets can be configured via Dashboard, Desktop app settings, `hermes moa configure [name]`, or `config.yaml` with explicit provider/model pairs allowing mixed providers.
- Default preset references: openai-codex:gpt-5.5 and openrouter:deepseek/deepseek-v4-pro; aggregator: openrouter:anthropic/claude-opus-4.8.
- Config supports `reference_temperature`, `aggregator_temperature`, `max_tokens`, `enabled`, and `reference_max_tokens` to cap advisor output only.
- MoA flow: resolve preset -> run references -> append outputs as private context -> call aggregator with tool schema -> execute aggregator tool calls -> repeat on next iteration.

## Concepts
- Mixture of Agents (MoA)
- reference models aggregator pattern
- config.yaml MoA presets
- hermes moa configure

## Files
- `config.yaml`
- `https://hermes-agent.nousresearch.com/docs/user-guide/features/mixture-of-agents`

_Importance: 5 · Confidence: 1_
