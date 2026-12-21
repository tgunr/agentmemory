---
type: discovery
title: Found Jev Router model in Kilo API catalog
description: Searching Kilo's /api/gateway/v1/models response for JEV
resource: agentmemory://observation/obs_mul7yq8t_dff0e05b3943
tags: ["Kilo API", "model catalog", "Jev Router", "TypeSafe System One", "LLM routing", "context length", "supported parameters", "discovery"]
timestamp: 2026-09-28T12:24:07.514188+00:00
source: agentmemory
session_id: 20260928_065934_a495fd
importance: 5
confidence: 1
---
# Summary

A script fetched the Kilo API model catalog and saved it locally for parsing. The catalog has 394 models and exactly one JEV-related entry, typesafe/jev-router, a router model with a 1,000,000-token context.

## Facts
- Fetched https://api.kilo.ai/api/gateway/v1/models with curl and saved the response to /tmp/kilo_models.json; file size 481093 bytes.
- The response is a JSON object with key data containing 394 models.
- Only one model matches 'jev': id typesafe/jev-router, name TypeSafe: Jev Router.
- Description says Jev Router picks the best model and reasoning effort per request, balancing quality, speed, and cost, and runs on Jev/TypeSafe's first System One model.
- Architecture: modality text+image+file+audio+video->text; input modalities audio, file, image, text, video; output modality text; tokenizer Router.
- Metadata: context_length 1000000; supported_parameters tools; pricing prompt and completion both -1; isFree false; mayTrainOnYourPrompts false; top_provider context_length and max_completion_tokens null; per_request_limits null; expiration_date null.

## Concepts
- Kilo API
- model catalog
- Jev Router
- TypeSafe System One
- LLM routing
- context length
- supported parameters

## Files
- `/tmp/kilo_models.json`

_Importance: 5 · Confidence: 1_
