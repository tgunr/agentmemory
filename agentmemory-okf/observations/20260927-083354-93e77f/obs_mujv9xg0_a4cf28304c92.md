---
type: Search
title: grep class definitions in nodes.js (lines 60-120 of class list)
description: Continued listing of node classes from /tmp/affinity-sdk/nodes.js
resource: agentmemory://observation/obs_mujv9xg0_a4cf28304c92
tags: ["affinity-sdk", "node class hierarchy", "raster node definitions", "search"]
timestamp: 2026-09-27T13:41:08.877929+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

Continued browsing the class list of nodes.js in the affinity-sdk repo, covering adjustment raster nodes (selective colour, shadows/highlights, split toning, threshold, tone compression/stretch, vibrance, white balance) and the start of filter raster nodes (add noise, bilateral/box blur, clarity, defringe, denoise, diffuse, diffuse glow, dust and scratch). Each follows the Parameters/RasterNode/RasterNodeDefinition triple pattern.

## Facts
- File: /tmp/affinity-sdk/nodes.js
- Command: grep -n "^class " nodes.js | sed -n '60,120p'
- Shows adjustment raster node classes from SelectiveColourAdjustmentParameters through WhiteBalanceAdjustmentRasterNodeDefinition (lines 3518-4366)
- Shows FilterRasterNode/EnclosureRasterNode base classes (lines 4369-4388)
- Shows filter node classes from AddNoiseFilter through DustAndScratchFilter (lines 4416-5318+)
- Each node type follows pattern: *Parameters extends HandleObject, *RasterNode extends parent, *RasterNodeDefinition extends parent Definition

## Concepts
- affinity-sdk
- node class hierarchy
- raster node definitions

## Files
- `/tmp/affinity-sdk/nodes.js`

_Importance: 3 · Confidence: 1_
