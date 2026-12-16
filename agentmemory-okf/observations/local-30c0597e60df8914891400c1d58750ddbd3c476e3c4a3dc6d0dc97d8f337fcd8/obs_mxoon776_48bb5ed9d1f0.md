---
type: Error
title: Vision analysis failed: unsupported endpoint
description: Attempt to analyze sheet_D.png via vision_analyze tool
resource: agentmemory://observation/obs_mxoon776_48bb5ed9d1f0
tags: ["vision analysis error", "endpoint routing failure", "multimodal support", "error"]
timestamp: 2026-12-15T12:33:28.626014+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 5
confidence: 1
---
# Summary

The attempt to use the vision_analyze tool to scan a contact sheet for gold conversion errors failed. The underlying model (subq-savant-1.4) or the current endpoint configuration does not support image input, resulting in a 404 error during the routing process.

## Facts
- Tool: vision_analyze
- Error code: 404
- Error message: No endpoints found that support image input
- Model used: subquadratic/subq-savant-1.4
- Input image path: /Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/sheet_D.png

## Concepts
- vision analysis error
- endpoint routing failure
- multimodal support

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/sheet_D.png`

_Importance: 5 · Confidence: 1_
