---
type: Observation
title: Viewed provider-catalogs skill for live LLM model and pricing research
description: Skill invoked to inspect reference material for provider catalog lookups
resource: agentmemory://observation/obs_mtyeymfs_63a2e781922b
tags: ["LLM provider catalog research", "model pricing comparison", "Kilo Gateway auto-routing", "OpenAI-compatible models endpoint", "observation"]
timestamp: 2026-09-12T13:21:17.845080+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

The agent viewed the provider-catalogs skill, which defines procedures for researching live LLM provider model lists and pricing across multiple providers. The skill emphasizes using live portal data over stale hardcoded lists, extracting via browser console when accessibility trees are truncated, cross-referencing sources like Nous Portal and OpenRouter, and noting model status (recommended/free/deprecated/experimental) with as-of dates. It also documents Kilo Gateway's auto-routing tiers and its OpenAI-compatible models endpoint.

## Facts
- Skill name: provider-catalogs
- Purpose: Research live LLM provider model catalogs and pricing for accurate reference materials
- Covers: Nous Portal, OpenRouter, Anthropic, OpenAI, Google, xAI, DeepSeek, Qwen, Moonshot, and similar unified-access providers
- Workflow steps: identify canonical source, extract structured data, cross-reference multiple sources, preserve provenance
- Key sources: portal.nousresearch.com/info, openrouter.ai/nousresearch, https://hermes-agent.nousresearch.com/docs/api/model-catalog.json
- Kilo Gateway catalog endpoint: https://api.kilo.ai/api/gateway/v1/models (OpenAI-compatible /v1/models JSON)
- Kilo auto-routing tiers: kilo-auto/frontier, kilo-auto/balanced, kilo-auto/efficient, kilo-auto/small, kilo-auto/free
- Hermes Agent catalog manifest does not include free-tier gating; determined live from Portal pricing endpoint (partition_nous_models_by_tier)

## Concepts
- LLM provider catalog research
- model pricing comparison
- Kilo Gateway auto-routing
- OpenAI-compatible models endpoint

## Files
- `provider-catalogs`

_Importance: 3 · Confidence: 1_
