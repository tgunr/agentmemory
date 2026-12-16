---
type: CommandRun
title: Inspect Audit JSON Logs
description: Analyzing pixel statistics and browser render audit files
resource: agentmemory://observation/obs_mxonulz5_6ff90f144005
tags: ["JSON schema inspection", "image quality auditing", "canvas rendering validation", "pixel statistics", "commandrun"]
timestamp: 2026-12-15T12:11:14.753380+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 3
confidence: 1
---
# Summary

Ran a python snippet to dump samples from two audit JSON files. This was done to understand the schema and content of the pixel statistics and browser rendering reports used for verifying image quality and canvas rendering.

## Facts
- audit/pixel_stats.json contains 227 entries of image metadata including dimensions, color distributions, and quality checks.
- The pixel stats include fields like 'white_pct_small', 'chroma_bad_pct_small', and 'js_gold_ok_by_chroma_and_size'.
- audit/browser_render.json contains 15 entries describing browser rendering modes (e.g., 'gold') and asset status.
- The 'rendered' field in browser logs shows 'canvas-gold' for several assets.

## Concepts
- JSON schema inspection
- image quality auditing
- canvas rendering validation
- pixel statistics

## Files
- `audit/pixel_stats.json`
- `audit/browser_render.json`

_Importance: 3 · Confidence: 1_
