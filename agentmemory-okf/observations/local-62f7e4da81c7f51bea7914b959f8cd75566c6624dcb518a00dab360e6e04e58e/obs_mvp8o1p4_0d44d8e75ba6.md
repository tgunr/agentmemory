---
type: discovery
title: Query Kilo.ai API for uncensored models
description: Filtering model listings for specific families and 'uncensored' tags
resource: agentmemory://observation/obs_mvp8o1p4_0d44d8e75ba6
tags: ["LLM model discovery", "uncensored models", "API data extraction", "model pricing", "discovery"]
timestamp: 2026-10-26T12:34:35.795743+00:00
source: agentmemory
session_id: local-62f7e4da81c7f51bea7914b959f8cd75566c6624dcb518a00dab360e6e04e58e
importance: 3
confidence: 1
---
# Summary

The agent executed a Python script to fetch and filter the model catalog from Kilo.ai. This was done to identify specific model families known for being uncensored or specialized for roleplay/creative writing.

## Facts
- Identified 'thedrummer/cydonia-24b-v4.1' and 'cognitivecomputations/dolphin-mistral-24b-venice-edition' as explicitly tagged 'uncensored'.
- Found various model families: AionLabs, Xiaomi (MiMo), TheDrummer, Nous Research (Hermes), Anthracite (Magnum), and Sao10K (Euryale).
- Pricing and context lengths were retrieved for these models via the Kilo.ai gateway API.

## Concepts
- LLM model discovery
- uncensored models
- API data extraction
- model pricing

## Files
- `https://api.kilo.ai/api/gateway/v1/models`

_Importance: 3 · Confidence: 1_
