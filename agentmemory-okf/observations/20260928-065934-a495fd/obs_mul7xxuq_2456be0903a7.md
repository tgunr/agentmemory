---
type: discovery
title: Viewed provider-catalogs skill definition
description: skill_view tool returned full skill content
resource: agentmemory://observation/obs_mul7xxuq_2456be0903a7
tags: ["LLM provider catalog research", "model pricing comparison", "Kilo Gateway auto-routing", "provider-catalogs skill", "discovery"]
timestamp: 2026-09-28T12:23:30.721421+00:00
source: agentmemory
session_id: 20260928_065934_a495fd
importance: 5
confidence: 1
---
# Summary

Viewed the provider-catalogs skill via skill_view, which defines how to research live LLM provider model catalogs and pricing. The skill documents sources (Nous Portal, OpenRouter, Hermes Agent catalog, provider pages), an extraction workflow, cross-referencing and provenance rules, and Kilo Gateway auto-routing tiers with its models endpoint.

## Facts
- Skill name: provider-catalogs; purpose is researching live LLM provider model catalogs and pricing for reference materials
- Covers Nous Portal, OpenRouter, Anthropic, OpenAI, Google, xAI, DeepSeek, Qwen, Moonshot, and similar unified-access providers
- Kilo Gateway live catalog at https://api.kilo.ai/api/gateway/v1/models returns OpenAI-compatible /v1/models JSON with pricing, context windows, and autoRouting.models arrays
- Kilo auto-routing tiers: kilo-auto/frontier, kilo-auto/balanced, kilo-auto/efficient
- Hermes Agent catalog JSON at https://hermes-agent.nousresearch.com/docs/api/model-catalog.json; free-tier gating determined live from Portal pricing endpoint via partition_nous_models_by_tier
- Workflow: identify canonical source, extract structured data (prefer document.body.innerText; fall back to console extraction if accessibility tree truncated), cross-reference sources, preserve provenance with as-of dates
- References per-session recipe and current deployment in references/kilo-usage-api.md for building usage/balance meters

## Concepts
- LLM provider catalog research
- model pricing comparison
- Kilo Gateway auto-routing
- provider-catalogs skill

## Files
- `references/kilo-usage-api.md`

_Importance: 5 · Confidence: 1_
