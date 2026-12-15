---
type: Error
title: Vision Analysis Failed: API Permission Error
description: Attempt to analyze dashboard image via vision_analyze tool
resource: agentmemory://observation/obs_mx99lo7v_3fbfccd3ebba
tags: ["BYOK (Bring Your Own Key)", "API permission error", "vision model access", "error"]
timestamp: 2026-12-04T17:35:50.491811+00:00
source: agentmemory
session_id: 20261204_113537_ced558
importance: 5
confidence: 1
---
# Summary

The vision_analyze tool failed to process an image because the provided API key lacks access to the specific model required for the task. This is a subscription tier restriction issue rather than a malformed request.

## Facts
- Error code: 403 (Forbidden)
- Error type: byok_error (Bring Your Own Key)
- Reason: API key does not have permission to access the requested model; model not available in current subscription tier
- Target image: /Users/davec/.hermes/cache/documents/native-inputs/a5ccbd268f8b7e1deebd2a908a83853d7ce5815d60da95fbd26b2986538e3978/dashboard_20261204_113436_6526f648_CleanShot_2026-12-04_at_11.34.15_831762.png

## Concepts
- BYOK (Bring Your Own Key)
- API permission error
- vision model access

## Files
- `/Users/davec/.hermes/cache/documents/native-inputs/a5ccbd268f8b7e1deebd2a908a83853d7ce5815d60da95fbd26b2986538e3978/dashboard_20261204_113436_6526f648_CleanShot_2026-12-04_at_11.34.15_831762.png`

_Importance: 5 · Confidence: 1_
