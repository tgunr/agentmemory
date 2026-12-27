---
type: Error
title: vision_analyze failed with 403 BYOK subscription tier error
description: Post-tool-call hook output showing image analysis request rejected due to API key permissions
resource: agentmemory://observation/obs_mx99ksel_3811bc52b0cb
tags: ["vision_analyze", "BYOK error", "API key permissions", "subscription tier", "image analysis failure", "error"]
timestamp: 2026-12-04T17:35:09.261127+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

A vision_analyze call to describe a dashboard screenshot failed with a 403 BYOK error because the configured API key does not have permission to access the requested model under the current subscription tier. No image analysis was produced; the error is purely an authentication/entitlement issue rather than a content problem.

## Facts
- tool_name: vision_analyze; status: error; is_error: true
- Error code 403: BYOK error, API key lacks permission for the model; provider message: model not available in subscription tier
- duration_ms: 2088; task_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
- tool_call_id: call_fPVKE5pnxasDtytgpadlOKqw; turn_id ends with :7e8ed304
- image_url: /Users/davec/.hermes/cache/documents/native-inputs/a5ccbd268f8b7e1deebd2a908a83853d7ce5815d60da95fbd26b2986538e3978/dashboard_20261204_113436_6526f648_CleanShot_2026-12-04_at_11.34.15_831762.png
- question requested: describe black vs colored regions, panel background/inlay, visible names or text

## Concepts
- vision_analyze
- BYOK error
- API key permissions
- subscription tier
- image analysis failure

## Files
- `/Users/davec/.hermes/cache/documents/native-inputs/a5ccbd268f8b7e1deebd2a908a83853d7ce5815d60da95fbd26b2986538e3978/dashboard_20261204_113436_6526f648_CleanShot_2026-12-04_at_11.34.15_831762.png`

_Importance: 5 · Confidence: 1_
