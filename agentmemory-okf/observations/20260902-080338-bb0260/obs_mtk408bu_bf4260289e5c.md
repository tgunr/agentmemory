---
type: Search
title: Hermes MoA default preset and prompt routing
description: Web search on Hermes Agent default MoA model and prompt behavior
resource: agentmemory://observation/obs_mtk408bu_bf4260289e5c
tags: ["Mixture of Agents", "MoA preset", "auxiliary model routing", "model resolution priority", "context compression", "prompt assembly", "Hermes Agent", "search"]
timestamp: 2026-09-02T13:05:50.630797+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 3
confidence: 1
---
# Summary

A web search on Hermes Agent documented default MoA prompt handling: /moa uses the default preset for one turn and restores the prior model after sending. It also clarified auxiliary model defaults, gateway model precedence, ephemeral system_prompt overrides, context-compression preservation, and prompt assembly. This helps predict which model receives a prompt and how conversation state is managed.

## Facts
- Hermes temporarily switches to the default Mixture of Agents (MoA) preset for one turn, sends the prompt, then restores the previous model afterward.
- /moa <prompt> runs one prompt through the default MoA preset; MoA presets appear as selectable models under a Mixture of Agents provider in every model picker.
- Auxiliary tasks such as vision, web summarization, and MoA may use a separate auxiliary model; by default auxiliary.*.provider is auto, routing these tasks to the main chat model selected in hermes model.
- Messaging gateway model resolution priority is session /model override, then channel_overrides, then global config; a user /model wins over the channel default.
- A system_prompt override in the messaging gateway replaces the global gateway prompt for that channel and is ephemeral, injected per turn rather than stored in history.
- When context compression triggers, middle turns are summarized while the first 3 and last 20 turns are always preserved.
- Prompt assembly includes a per-surface platform hint (Layer 10) for platforms such as Telegram, WhatsApp, Slack, and CLI.

## Concepts
- Mixture of Agents
- MoA preset
- auxiliary model routing
- model resolution priority
- context compression
- prompt assembly
- Hermes Agent

_Importance: 3 · Confidence: 1_
