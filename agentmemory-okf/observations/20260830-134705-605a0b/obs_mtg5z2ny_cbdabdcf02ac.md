---
type: Search
title: Search found Ollama routing and provider config context
description: Searched /Users/davec for ollama with content output and limit 20
resource: agentmemory://observation/obs_mtg5z2ny_cbdabdcf02ac
tags: ["Ollama provider routing", "model selection routing", "Kilo Nous Ollama", "config.yaml provider settings", "plugins.enabled", "prompt-time router template", "ollama-launch local provider", "search"]
timestamp: 2026-08-30T18:49:51.162599+00:00
source: agentmemory
session_id: 20260830_134705_605a0b
importance: 5
confidence: 1
---
# Summary

A filesystem search for ollama surfaced documentation and configuration notes about model routing across Kilo, Nous, and Ollama. The key finding is a possible provider mismatch: the active default is Nous, while the Ollama provider alias is present but not enabled. This matters for diagnosing why automatic model selection may not use Ollama as expected.

## Facts
- Search pattern was ollama in /Users/davec with limit 20 and content output, returning 20 matches.
- A Hermes bundle note says the user uses Kilo, Nous, and Ollama providers and wants help choosing cost-efficient models or auto-selecting a model.
- The current config.yaml shows model.provider: nous with default model stepfun/step-3.7-flash:free, while providers.ollama-launch is present but disabled by absence from plugins.enabled.
- The assistant skill expects Ollama provider IDs such as ollama, ollama-launch, or custom, but the observed alias is nonstandard and disjoint from the active default provider.
- The model-selection-routing skill describes prompt-time routing across Kilo, Nous, and Ollama to choose the cheapest viable provider/model, with a template output containing PROVIDER, MODEL, REASON, and COST_SIGNAL.
- Router template options include kilocode, nous, openrouter, and ollama-launch; ollama-launch is a local Ollama provider alias with many local models and fallback gemma4:12b-mlx.
- Disabled plugins include nous-provider and ollama-cloud-provider, but these are plugins rather than the configured providers themselves.

## Concepts
- Ollama provider routing
- model selection routing
- Kilo Nous Ollama
- config.yaml provider settings
- plugins.enabled
- prompt-time router template
- ollama-launch local provider

## Files
- `/Users/davec/data/consolidated-okf/bundle/hermes__20260721_061945_d50974.md`
- `/Users/davec/jo/skills/creative/popular-web-designs/templates/ollama.md`
- `/Users/davec/.hermes/skills/ollama/ollama-management/SKILL.md`

_Importance: 5 · Confidence: 1_
