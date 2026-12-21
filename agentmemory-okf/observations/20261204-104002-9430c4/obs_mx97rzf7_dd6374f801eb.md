---
type: Error
title: vision_analyze failed with 403 BYOK model permission error
description: Attempted image analysis of a DXF gallery preview PNG blocked by subscription tier
resource: agentmemory://observation/obs_mx97rzf7_dd6374f801eb
tags: ["vision_analyze", "BYOK API key permissions", "HTTP 403 authorization error", "subscription tier model access", "DXF image analysis", "图像分析失败", "error"]
timestamp: 2026-12-04T16:44:45.715027+00:00
source: agentmemory
session_id: 20261204_104002_9430c4
importance: 4
confidence: 1
---
# Summary

The vision_analyze tool was invoked to describe a rendered DXF preview image (lines, background, enclosed regions) but failed after ~13 seconds with an HTTP 403 BYOK error stating the API key lacks permission for the requested vision model in the current subscription tier. This is an authorization/configuration issue rather than an image problem, so alternatives are needed: switch to an available vision model, upgrade tier, or use a non-vision approach (e.g., parse DXF entities directly).

## Facts
- Tool: vision_analyze, status "error", is_error true, duration 13033 ms
- Error code 403 (byok_error): "[BYOK] Your API key does not have permission to access this model"
- Provider message: "This model is not available in your subscription tier"
- Input image_url: /Users/davec/.hermes/cache/scratch/gallery-preview/1.dxf.png
- Question asked: "Describe image, especially lines, background and enclosed regions."
- task_id sa-0-6aa25226; tool_call_id call_HMoF2yeRE1szDU1Fb7sdVyq8; turn 20261204_104002_9430c4
- Tool output returned success:false with the same error in both "error" and "analysis" fields

## Concepts
- vision_analyze
- BYOK API key permissions
- HTTP 403 authorization error
- subscription tier model access
- DXF image analysis
- 图像分析失败

## Files
- `/Users/davec/.hermes/cache/scratch/gallery-preview/1.dxf.png`

_Importance: 4 · Confidence: 1_
