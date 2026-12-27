---
type: Error
title: Vision analysis failed due to BYOK model permission
description: Image analysis request for a dashboard design screenshot failed before visual inspection.
resource: agentmemory://observation/obs_mx99lbhq_c151f9245ee5
tags: ["vision_analyze", "BYOK API permissions", "image analysis error", "dashboard design", "error"]
timestamp: 2026-12-04T17:35:33.998337+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 3
confidence: 1
---
# Summary

A vision_analyze call attempted to inspect a dashboard screenshot and explain its design, color/panel/inlay layering, and controls. It failed before analysis because the configured BYOK API key cannot access the model, returning HTTP 403 that the model is not available in the subscription tier. No visual design information was extracted.

## Facts
- vision_analyze was called with an image URL and a question about design, black versus color regions, panel background versus inlay, layering, and visible controls or examples relevant to identifying inlay regions.
- The call failed with status error and is_error true; duration_ms was 8940.
- The error was HTTP 403 with error_type byok_error: the API key does not have permission to access the model, and the model is not available in the subscription tier.
- No image analysis or design details were produced.
- task_id was sa-0-16794fa9 and tool_call_id was call_71965cae4d7b4a4ea2805e25408f2463.

## Concepts
- vision_analyze
- BYOK API permissions
- image analysis error
- dashboard design

## Files
- `/Users/davec/.hermes/cache/documents/native-inputs/a5ccbd268f8b7e1deebd2a908a83853d7ce5815d60da95fbd26b2986538e3978/dashboard_20261204_113436_6526f648_CleanShot_2026-12-04_at_11.34.15_831762.png`

_Importance: 3 · Confidence: 1_
