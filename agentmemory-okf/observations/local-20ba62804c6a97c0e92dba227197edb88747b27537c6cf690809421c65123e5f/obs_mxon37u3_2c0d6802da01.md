---
type: CommandRun
title: Run chroma-based image quality audit
description: Executing exact_chroma.py to validate thumbnail pixel stats
resource: agentmemory://observation/obs_mxon37u3_2c0d6802da01
tags: ["image quality audit", "pixel histogram analysis", "chroma validation", "PIL ImageChops", "commandrun"]
timestamp: 2026-12-15T11:49:56.715260+00:00
source: agentmemory
session_id: local-20ba62804c6a97c0e92dba227197edb88747b27537c6cf690809421c65123e5f
importance: 6
confidence: 1
---
# Summary

A custom Python script was created and executed to perform a deep audit of thumbnail image quality by analyzing pixel histograms. This validates the existing `pixel_stats.json` against actual image content to predict which images will fail a JavaScript-based gold standard check.

## Facts
- The script `exact_chroma.py` calculates "bad pixels" using PIL ImageChops to find color variance.
- A pixel is considered "bad" if its luminance/chroma variance exceeds a threshold.
- The audit identified 21 images failing the `js_gold_ok_by_chroma_and_size` check.
- Failures include significant percentage spikes, e.g., `/panels/thumbs/Flow/Flow.png.png` at 80.22% bad pixels.
- Threshold for failure is `max(10, n * 0.001)` bad pixels.

## Concepts
- image quality audit
- pixel histogram analysis
- chroma validation
- PIL ImageChops

## Files
- `exact_chroma.py`
- `audit/pixel_stats.json`
- `audit/inventory_raw.json`

_Importance: 6 · Confidence: 1_
