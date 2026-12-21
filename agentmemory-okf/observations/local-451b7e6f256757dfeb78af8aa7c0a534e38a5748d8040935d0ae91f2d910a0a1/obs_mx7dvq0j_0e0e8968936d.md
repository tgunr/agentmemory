---
type: discovery
title: Inspect material presets JSON for Mitinu laser/CNC project
description: Explored /tmp/hermes-verify-mxs/extracted/materials/material.json to understand the material and parameter schema
resource: agentmemory://observation/obs_mx7dvq0j_0e0e8968936d
tags: ["laser cutting parameters", "material presets", "JSON schema inspection", "vector cutting", "ai_matrix", "ZY015 device", "lifting platform process", "breakpoint and cutting drop settings", "discovery"]
timestamp: 2026-12-03T10:00:05.491262+00:00
source: agentmemory
session_id: local-451b7e6f256757dfeb78af8aa7c0a534e38a5748d8040935d0ae91f2d910a0a1
importance: 4
confidence: 1
---
# Summary

A terminal inspection revealed the structure of a material preset JSON for a laser/CNC cutting workflow. The dataset defines two Basswood plywood 1/8" (3mm) materials, one named Cut and one named Score, each with machine parameter presets tied to the ZY015 device. This schema detail matters for generating or validating job parameters and preset handling.

## Facts
- Top-level JSON keys are ['_exportedFrom', '_exportedAt', 'materials'].
- The file contains 2 materials.
- Material 1 ID: local_4ee92ee9-60f1-4dce-9403-22abed9214f6; name: 1/8"(3mm) Basswood Plywood Mitinu Cut; thickness: 2.87; empty category/annotations/customCategory; image: images/local_4ee92ee9-60f1-4dce-9403-22abed9214f6/cover.webp.
- Material 1 has 3 parameters: local_param_a0df3f41-6aad-46dd-9998-345494d5b662 "Precision", local_param_2d3d5ad6-a007-45f7-aec9-5a013b38a04c "Fastest", local_param_93c35231-3ba7-425b-a8f0-7510044af03c "Best" (isDefault True).
- All parameters have processingTypeCode VECTOR_CUTTING and processingModeCode LIFTING_PLATFORM_PROCESS, source ai_matrix, deviceCode ZY015, and effectImage under images/local_4ee92ee9-60f1-4dce-9403-22abed9214f6/local_param_*/effect.webp.
- Each parameter rawData has 20 keys: airPump, breakPointCount, breakPointDistance, breakPointGenMode, breakPointMode, breakPointPower, breakPointSize, cuttingDrop, cuttingDropValue, descentIntervalDescent, descentPerStep, enableBreakPoint, firstCuttingDropValue, laser, power, powerCutoff, powerCutoffValue, processHead, repeat, sinkingMethod, speed.
- Material 2 ID local_f6b65d84-42af-4544-99fd-ed77fc29d8ad, name "1/8\"(3mm) Basswood Plywood Mitinu Score", but its thickness and parameters were not shown because output was truncated.

## Concepts
- laser cutting parameters
- material presets
- JSON schema inspection
- vector cutting
- ai_matrix
- ZY015 device
- lifting platform process
- breakpoint and cutting drop settings

## Files
- `/tmp/hermes-verify-mxs/extracted/materials/material.json`

_Importance: 4 · Confidence: 1_
