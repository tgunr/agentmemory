---
type: Error
title: vision_analyze failed: non-image data rejected
description: Tool requires base64-encoded images, not file paths
resource: agentmemory://observation/obs_muiwfio7_8bd464443588
tags: ["vision analysis", "base64 image encoding", "error"]
timestamp: 2026-09-26T21:25:43.107976+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 2
confidence: 1
---
# Summary

The vision_analyze tool could not process /tmp/dxf_vibrant_print.png because the sandbox only accepts base64-encoded image data, not file paths. The requested analysis of shape colors and vibrancy was not performed.

## Facts
- Tool: vision_analyze
- Input path: /tmp/dxf_vibrant_print.png
- Error: sandbox returned non-image data; only base64 data is allowed
- success: false

## Concepts
- vision analysis
- base64 image encoding

## Files
- `/tmp/dxf_vibrant_print.png`

_Importance: 2 · Confidence: 1_
