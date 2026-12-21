---
type: Error
title: Vision image analysis failed due to API key permissions
description: vision_analyze call to describe an image for website alt text
resource: agentmemory://observation/obs_mx90n9r0_bbd3bb1dd141
tags: ["vision_analyze", "BYOK API permissions", "image alt text", "image analysis", "error"]
timestamp: 2026-12-04T13:25:08.508665+00:00
source: agentmemory
session_id: 20261204_072417_38d072
importance: 3
confidence: 1
---
# Summary

A vision_analyze request for the image at /Users/davec/.hermes/cache/scratch/cc586.png failed because the model provider denied access to the model. The request was intended to produce image description text for website alt text, but no analysis or alt text was generated.

## Facts
- vision_analyze returned success=false and is_error=true with status error.
- The tool input used image_url /Users/davec/.hermes/cache/scratch/cc586.png and asked to describe the image for website alt text.
- The provider returned HTTP 403 with error_type byok_error: the API key does not have permission to access this model, and the model is not available in the subscription tier.
- The task_id was sa-1-39034b9e.

## Concepts
- vision_analyze
- BYOK API permissions
- image alt text
- image analysis

## Files
- `/Users/davec/.hermes/cache/scratch/cc586.png`

_Importance: 3 · Confidence: 1_
