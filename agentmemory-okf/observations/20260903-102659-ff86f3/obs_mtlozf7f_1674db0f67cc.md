---
type: discovery
title: Provider catalog research skill for live LLM pricing
description: Loaded provider-catalogs skill for model catalogs, pricing, API coverage, and freshness-sensitive research.
resource: agentmemory://observation/obs_mtlozf7f_1674db0f67cc
tags: ["LLM provider catalogs", "model pricing", "Nous Portal", "OpenRouter", "Hermes Agent model catalog", "Kilo Gateway auto-routing", "JS-rendered page extraction", "OpenAI-compatible API", "discovery"]
timestamp: 2026-09-03T15:40:50.999626+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 3
confidence: 1
---
# Summary

The agent loaded the provider-catalogs skill to support accurate, current LLM model and pricing research. The skill defines canonical sources, extraction fallbacks for JS-rendered or truncated pages, cross-checking rules, and Kilo Gateway auto-routing details. This matters because stale hardcoded lists and unverified pricing can lead to incorrect reference materials or model selection.

## Facts
- The provider-catalogs skill guides research into live LLM provider model catalogs and pricing when user asks for model lists, pricing comparisons, API coverage, or what models are available on a provider, especially with freshness concerns or truncated/JS-rendered pages.
- Canonical sources include Nous Portal at portal.nousresearch.com/info for live pricing, MOCA, and tool add-ons; OpenRouter at openrouter.ai/nousresearch for model descriptions, token usage, and benchmark context; and Hermes Agent catalog JSON at https://hermes-agent.nousresearch.com/docs/api/model-catalog.json for dynamically updated models Hermes Agent surfaces.
- The Hermes catalog manifest does not include free-tier gating; free-tier status is determined live from the Portal pricing endpoint using partition_nous_models_by_tier.
- Extraction should try document.body.innerText plain text first; if an accessibility tree is truncated with [... N more lines truncated], fall back to browser console extraction instead of scrolling or re-snapshots. Fetch JSON manifests directly with browser navigation when web_extract is blocked, because Brave Free search backend can return 429 or fail extraction.
- Cross-reference multiple sources, preserve provenance for recommended/free/deprecated-for-Hermes-Agent/experimental status, investigate discrepancies such as Portal saying $0.05/M in versus OpenRouter listing $0.13/M in, and include an as-of date because provider catalogs change monthly.
- Kilo Gateway at https://api.kilo.ai/api/gateway/v1/models returns OpenAI-compatible /v1/models JSON with pricing, context windows, and autoRouting.models arrays for the kilo-auto/* tier.
- Kilo auto-routing tiers include kilo-auto/frontier for highest performance and capability, kilo-auto/balanced for price-capability balance, kilo-auto/efficient for routing to the cheapest model that gets the job done based on continuously benchmarked accuracy and cost, and kilo-auto/small for routing to a small model; these first four are not free.

## Concepts
- LLM provider catalogs
- model pricing
- Nous Portal
- OpenRouter
- Hermes Agent model catalog
- Kilo Gateway auto-routing
- JS-rendered page extraction
- OpenAI-compatible API

_Importance: 3 · Confidence: 1_
