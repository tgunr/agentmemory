---
type: subagent
title: provider-catalogs skill definition viewed
description: Skill for researching live LLM provider model catalogs and pricing
resource: agentmemory://observation/obs_mudyfi1i_97bc3da7f24d
tags: ["LLM provider catalog research", "pricing comparison", "auto-routing tiers", "Kilo Gateway", "Nous Portal", "OpenRouter", "Hermes Agent catalog", "subagent"]
timestamp: 2026-09-23T10:22:50.642315+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

The user viewed the provider-catalogs skill, which defines a workflow for researching live LLM provider model catalogs and pricing. It covers multiple providers including Nous Portal, OpenRouter, and Kilo Gateway, emphasizing live data extraction over stale hardcoded lists and cross-referencing sources for provenance. The skill is used when users ask for model lists, pricing comparisons, API coverage, or building usage dashboards.

## Facts
- Skill name: provider-catalogs
- Purpose: Research live LLM provider model catalogs and pricing for accurate reference materials
- Covers: Nous Portal, OpenRouter, Anthropic, OpenAI, Google, xAI, DeepSeek, Qwen, Moonshot, and unified-access providers
- Workflow: identify canonical source, extract structured data, cross-reference multiple sources, preserve provenance
- Kilo Gateway catalog at https://api.kilo.ai/api/gateway/v1/models returns OpenAI-compatible /v1/models JSON
- Auto-routing tiers: kilo-auto/frontier, kilo-auto/balanced, kilo-auto/efficient
- Referenced file: references/kilo-usage-api.md for per-session recipe and current deployment

## Concepts
- LLM provider catalog research
- pricing comparison
- auto-routing tiers
- Kilo Gateway
- Nous Portal
- OpenRouter
- Hermes Agent catalog

## Files
- `references/kilo-usage-api.md`

_Importance: 5 · Confidence: 1_
