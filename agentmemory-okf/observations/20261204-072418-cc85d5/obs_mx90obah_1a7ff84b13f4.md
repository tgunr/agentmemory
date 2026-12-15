---
type: Error
title: Vision analysis failed due to API permission error
description: Attempted to analyze a screenshot using vision_analyze tool
resource: agentmemory://observation/obs_mx90obah_1a7ff84b13f4
tags: ["API permission error", "BYOK (Bring Your Own Key)", "Vision model access", "403 Forbidden", "error"]
timestamp: 2026-12-04T13:25:57.161774+00:00
source: agentmemory
session_id: 20261204_072418_cc85d5
importance: 5
confidence: 1
---
# Summary

The vision_analyze tool failed to process a screenshot because the provided API key lacks the necessary permissions for the requested model. This is a subscription tier limitation rather than a file or request format issue.

## Facts
- Error code: 403
- Error type: byok_error
- Reason: API key does not have permission to access the specific model in the current subscription tier
- Target image: /Users/davec/.config/browser-harness/tmp/p-5b78c7f012ec/shot.png

## Concepts
- API permission error
- BYOK (Bring Your Own Key)
- Vision model access
- 403 Forbidden

## Files
- `/Users/davec/.config/browser-harness/tmp/p-5b78c7f012ec/shot.png`

_Importance: 5 · Confidence: 1_
