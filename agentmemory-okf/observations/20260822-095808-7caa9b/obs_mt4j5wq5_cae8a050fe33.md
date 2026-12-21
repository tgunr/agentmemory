---
type: Search
title: Kilo Code free models: docs pages on free tier and hosted model catalog
description: Web search for which free models Kilo Code offers and its default hosted model
resource: agentmemory://observation/obs_mt4j5wq5_cae8a050fe33
tags: ["Kilo Code free models", "免费模型", "model routing and providers", "BYOK (bring your own key)", "local vs hosted inference", "credits and rate limits", "autocomplete model configuration", "search"]
timestamp: 2026-08-22T15:25:50.955158+00:00
source: agentmemory
session_id: 20260822_095808_7caa9b
importance: 4
confidence: 1
---
# Summary

A web search was run to determine which free models Kilo Code provides and which model is hosted by default. The results point to three authoritative Kilo pages: a free-models ranking page, a "Using Kilo for Free" getting-started guide, and the gateway Models & Providers docs. Key takeaways: free ($0 input/$0 output) models are available to both authenticated and anonymous users under rate limits, and free models can be configured independently across agentic chat, autocomplete, and background tasks — though all three consume credits by default. No explicit default hosted model was identified from these snippets.

## Facts
- kilo.ai/landing/free-models ranks free models (only active hosted models with $0 input and $0 output pricing plus eligible promoted KiloBench results appear in the ranked section); unbenchmarked free models remain in a newest-first catalog.
- Kilo offers free models alongside 500+ hosted, local, and BYOK options.
- Kilo uses AI model inference in three places, each configurable to use free models: Agentic interactions (VS Code/JetBrains IDE extensions, CLI, cloud services like App Builder and Code Reviewer), Autocomplete (IDE only), and Background tasks (session titles and context summarization).
- Each of those three surfaces consumes credits by default.
- kilo.ai/docs/gateway/models-and-providers: model is passed as the `model` parameter; several models are available at no cost subject to rate limits; free models are available to both authenticated and anonymous users.
- Named models mentioned as zero-cost options: MiniMax M3 and Nemotron 3 Ultra; plus free tiers of major models.
- Local models can be run offline (prompts never leave the network) and switching between local and hosted requires no workflow change.
- The search did not surface an explicit statement naming Kilo's default hosted model.

## Concepts
- Kilo Code free models
- 免费模型
- model routing and providers
- BYOK (bring your own key)
- local vs hosted inference
- credits and rate limits
- autocomplete model configuration

## Files
- `https://kilo.ai/landing/free-models`
- `https://kilo.ai/docs/getting-started/using-kilo-for-free`
- `https://kilo.ai/docs/gateway/models-and-providers`

_Importance: 4 · Confidence: 1_
