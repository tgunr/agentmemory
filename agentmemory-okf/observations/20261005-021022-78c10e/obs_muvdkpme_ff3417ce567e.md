---
type: Error
title: vision_analyze failed: StepFun 429 rate limit
description: Image /tmp/111_served.png could not be analyzed
resource: agentmemory://observation/obs_muvdkpme_ff3417ce567e
tags: ["rate limit", "vision analysis", "provider concurrency", "error"]
timestamp: 2026-10-05T14:58:52.895567+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

A vision_analyze call intended to inspect /tmp/111_served.png for blankness and drawn content fraction failed because the StepFun provider hit its concurrency ceiling (401/400). No image content was analyzed; retry later or switch to OpenRouter capacity.

## Facts
- Tool vision_analyze invoked on /tmp/111_served.png to check if blank/dark and fraction drawn
- Request failed with HTTP 429 from provider StepFun
- Concurrency limit reached: current 401, limit 400
- Provider is_byok true; remedy suggests topping up or removing key to use OpenRouter capacity
- Image analysis did not complete; no answer returned

## Concepts
- rate limit
- vision analysis
- provider concurrency

## Files
- `/tmp/111_served.png`

_Importance: 4 · Confidence: 1_
