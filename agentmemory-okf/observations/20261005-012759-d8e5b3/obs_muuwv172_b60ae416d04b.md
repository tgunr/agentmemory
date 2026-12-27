---
type: CommandRun
title: Model selection router tested with 8 sample prompts
description: Routers prompts to kilocode provider with kilo-auto models
resource: agentmemory://observation/obs_muuwv172_b60ae416d04b
tags: ["model selection routing", "LLM provider selection", "cost-aware model routing", "kilo-auto model tiering", "commandrun"]
timestamp: 2026-10-05T07:11:01.067014+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

A batch test of the Hermes model-selection router was run against 8 user prompts. The router consistently selected the kilocode provider, using kilo-auto/efficient for general tasks and kilo-auto/free for cheap tasks, with OLLAMA_AVAILABLE at 100 and low cost signals across all cases. This validates the routing logic maps intent to appropriate model tier and provider.

## Facts
- Script: ~/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py
- 8 prompts tested covering general, cheap, legal, HVAC, and project-move intents
- All prompts routed to PROVIDER: kilocode with COST_SIGNAL: low and OLLAMA_AVAILABLE: 100
- General tasks assigned MODEL: kilo-auto/efficient; cheap tasks assigned MODEL: kilo-auto/free
- TASK_TYPE classified as general for 6 prompts, cheap for 2 prompts
- Exit code 0, no errors

## Concepts
- model selection routing
- LLM provider selection
- cost-aware model routing
- kilo-auto model tiering

## Files
- `~/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`

_Importance: 5 · Confidence: 1_
