---
type: discovery
title: Viewed provider-catalogs skill definition
description: skill_view tool returned skill content for provider-catalogs
resource: agentmemory://observation/obs_mudzekdt_a3e5660c7ea3
tags: ["provider catalog research", "LLM pricing", "model catalog", "Kilo Gateway", "discovery"]
timestamp: 2026-09-23T10:50:06.635916+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

The agent invoked skill_view to retrieve the provider-catalogs skill, which defines procedures for researching live LLM provider model catalogs and pricing. The skill outlines a four-step workflow for extracting structured pricing data from dynamic/JS-rendered sources and lists specific endpoints for Nous Portal, OpenRouter, Hermes Agent, and Kilo Gateway. This matters because it establishes the reference methodology for any future model list, pricing comparison, or API coverage research tasks.

## Facts
- Skill name: provider-catalogs
- Purpose: Research live LLM provider model catalogs and pricing for accurate reference materials
- Covered providers: Nous Portal, OpenRouter, Anthropic, OpenAI, Google, xAI, DeepSeek, Qwen, Moonshot, and similar unified-access providers
- Kilo Gateway catalog URL: https://api.kilo.ai/api/gateway/v1/models
- Hermes Agent catalog JSON: https://hermes-agent.nousresearch.com/docs/api/model-catalog.json
- Workflow includes: identify canonical source, extract structured data, cross-reference multiple sources, preserve provenance
- Skill output was truncated after describing Kilo auto-routing tiers

## Concepts
- provider catalog research
- LLM pricing
- model catalog
- Kilo Gateway

## Files
- `references/kilo-usage-api.md`

_Importance: 5 · Confidence: 1_
