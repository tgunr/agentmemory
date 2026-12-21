---
type: Search
title: Hermes Mixture of Agents default provider routing
description: web_search for Hermes Mixture of Agents provider default routing
resource: agentmemory://observation/obs_mtk429kf_9ef1ca73cc97
tags: ["Mixture of Agents", "MoA provider routing", "Hermes Agent virtual model provider", "search"]
timestamp: 2026-09-02T13:07:25.546992+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 5
confidence: 1
---
# Summary

Searched for how Hermes routes the default Mixture of Agents provider. Results confirm MoA is a virtual provider where reference models provide analysis to an aggregator that acts as the model. Default preset is selected with /model default --provider moa; /moa runs a one-shot turn through the default preset then restores the previous model. Normal agent capabilities (tools, interrupts, transcripts) are preserved.

## Facts
- Hermes Mixture of Agents (MoA) is a virtual model provider where reference models run first and the aggregator is the acting model that writes responses and emits tool calls.
- MoA presets are selected via /model default --provider moa or /model <preset> --provider moa in CLI/TUI/gateway.
- /moa is a one-shot shortcut: runs a single turn through the default MoA preset, then restores the previous model.
- MoA preserves Hermes' normal agent loop: tool calls, follow-up iterations, interrupts, transcript persistence, and session context.
- Sources: NOUS RESEARCH Hermes Agent docs and multiple third-party guides, all consistent on default routing behavior.

## Concepts
- Mixture of Agents
- MoA provider routing
- Hermes Agent virtual model provider

## Files
- `https://hermes-agent.nousresearch.com/docs/user-guide/features/mixture-of-agents`
- `https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/mixture-of-agents.md`

_Importance: 5 · Confidence: 1_
