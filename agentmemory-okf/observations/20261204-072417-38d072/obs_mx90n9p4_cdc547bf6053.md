---
type: Error
title: Vision image analysis failed due to API key permissions
description: vision_analyze attempted to describe a cached image for website alt text but returned a 403 BYOK error.
resource: agentmemory://observation/obs_mx90n9p4_cdc547bf6053
tags: ["vision_analyze", "image alt text generation", "BYOK API key permissions", "model subscription tier", "error"]
timestamp: 2026-12-04T13:25:08.440052+00:00
source: agentmemory
session_id: 20261204_072417_38d072
importance: 3
confidence: 1
---
# Summary

The agent tried to analyze a cached image so it could generate website alt text, but the vision model request was rejected before analysis completed. No image description or alt text was produced because of an API key permission or subscription-tier limitation.

## Facts
- vision_analyze was called with image_url /Users/davec/.hermes/cache/scratch/cc561.png and the question Describe image for website alt text.
- The tool returned success false and an error explaining that the API key does not have permission to access the model or that the model is not available in the subscription tier.
- The provider error code was 403 with error_type byok_error.
- The associated task ID was sa-1-39034b9e.

## Concepts
- vision_analyze
- image alt text generation
- BYOK API key permissions
- model subscription tier

## Files
- `/Users/davec/.hermes/cache/scratch/cc561.png`

_Importance: 3 · Confidence: 1_
