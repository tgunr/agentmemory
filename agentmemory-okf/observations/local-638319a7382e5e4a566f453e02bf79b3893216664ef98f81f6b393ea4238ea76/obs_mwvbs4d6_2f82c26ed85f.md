---
type: Error
title: Vision Analysis Failed: 403 Forbidden
description: Attempted to analyze image via vision_analyze tool
resource: agentmemory://observation/obs_mwvbs4d6_2f82c26ed85f
tags: ["vision model access", "BYOK API error", "subscription tier restriction", "403 Forbidden", "error"]
timestamp: 2026-11-24T23:28:04.122367+00:00
source: agentmemory
session_id: local-638319a7382e5e4a566f453e02bf79b3893216664ef98f81f6b393ea4238ea76
importance: 5
confidence: 1
---
# Summary

The vision_analyze tool failed to process the requested image because the current API key/subscription tier lacks permissions for the specified vision model. This is a configuration or billing-related error preventing image description tasks.

## Facts
- Error code 403: [BYOK] Your API key does not have permission to access this model
- Provider message: This model is not available in your subscription tier
- Target image: /Volumes/design/Etsy/4_longpanel/png/1.png

## Concepts
- vision model access
- BYOK API error
- subscription tier restriction
- 403 Forbidden

## Files
- `/Volumes/design/Etsy/4_longpanel/png/1.png`

_Importance: 5 · Confidence: 1_
