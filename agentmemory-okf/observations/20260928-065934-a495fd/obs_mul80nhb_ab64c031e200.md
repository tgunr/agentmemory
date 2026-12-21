---
type: CommandRun
title: Probed OpenRouter Jev Router model metadata
description: Fetched OpenRouter API endpoints and model page for TypeSafe Jev Router
resource: agentmemory://observation/obs_mul80nhb_ab64c031e200
tags: ["OpenRouter API", "model routing", "Jev Router", "TypeSafe", "endpoint metadata", "HTTP fetch", "commandrun"]
timestamp: 2026-09-28T12:25:37.244171+00:00
source: agentmemory
session_id: 20260928_065934_a495fd
importance: 3
confidence: 1
---
# Summary

The agent inspected OpenRouter metadata for TypeSafe's Jev Router routing model and its model page. The API endpoint list was empty, while the fetched HTML page was large enough to contain model documentation or content.

## Facts
- OpenRouter API request to https://openrouter.ai/api/v1/models/typesafe/jev-router/endpoints returned JSON with data.id typesafe/jev-router and data.endpoints empty.
- The model name is TypeSafe: Jev Router, created at timestamp 1790363560.
- Description states Jev Router picks the best model and reasoning effort per request, balancing quality, speed, and cost, and runs on Jev, TypeSafe's first System One model.
- Architecture reports tokenizer Router, input modalities audio, file, image, text, video, output modality text, and combined modality text, image, file, audio, video to text.
- A Mozilla user-agent request to https://openrouter.ai/typesafe/jev-router saved HTML to /tmp/or_jev.html, which was 321519 bytes.
- The execute_code observation succeeded with two terminal calls completed in 17.35 seconds.

## Concepts
- OpenRouter API
- model routing
- Jev Router
- TypeSafe
- endpoint metadata
- HTTP fetch

## Files
- `/tmp/or_jev.html`

_Importance: 3 · Confidence: 1_
