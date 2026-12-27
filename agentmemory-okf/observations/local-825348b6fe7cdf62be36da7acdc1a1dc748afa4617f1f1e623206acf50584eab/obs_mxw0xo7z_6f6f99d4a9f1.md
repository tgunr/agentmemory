---
type: file_edit
title: Add "kilo" to ROUTING_VENDORS in config.py
description: Routing vendors now include kilo alongside openrouter and vercel
resource: agentmemory://observation/obs_mxw0xo7z_6f6f99d4a9f1
tags: ["routing vendors", "model provider routing", "config constants", "file_edit"]
timestamp: 2026-12-20T15:51:55.871205+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

The routing vendor set was updated to include "kilo", indicating kilo routes to another company's model based on the model prefix rather than owning the screen directly. This keeps vendor routing classification consistent with openrouter and vercel.

## Facts
- File edited: /Users/davec/Work/freefall/src/freefall/config.py
- ROUTING_VENDORS changed from frozenset({"openrouter", "vercel"}) to frozenset({"openrouter", "vercel", "kilo"})
- Patch succeeded with no lint errors

## Concepts
- routing vendors
- model provider routing
- config constants

## Files
- `/Users/davec/Work/freefall/src/freefall/config.py`

_Importance: 5 · Confidence: 1_
