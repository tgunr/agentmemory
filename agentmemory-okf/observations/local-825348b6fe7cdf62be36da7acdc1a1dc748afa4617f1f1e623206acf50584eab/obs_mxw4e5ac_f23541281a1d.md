---
type: Search
title: Grepped live backend attributes across three providers
description: Searched BENCHMARKS.md and gemini/openai/qwen live backends for config keys
resource: agentmemory://observation/obs_mxw4e5ac_f23541281a1d
tags: ["live streaming backends", "audio/video configuration", "画像クロッピング / image cropping", "FPS and audio rate settings", "search"]
timestamp: 2026-12-20T17:28:43.332487+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Ran a terminal grep to locate "live" mentions in BENCHMARKS.md and extract backend attribute configuration (max_fps, audio_rate, prefers_crops, keep_images) from the three live streaming backends. This surfaces how each provider configures frame rate, audio sample rate, and image cropping behavior for live sessions.

## Facts
- Command completed successfully with exit_code 0 and no error
- BENCHMARKS.md references "live" at lines 23 and 119
- src/freefall/live/gemini.py: max_fps=1.0, audio_rate=16_000, prefers_crops=False
- src/freefall/live/openai.py: max_fps=0.5, audio_rate=24_000, prefers_crops=True, keep_images=2
- src/freefall/live/qwen.py: max_fps=1.0, audio_rate=16_000, prefers_crops=False
- openai.py line 127 overrides prefers_crops=False; lines 147/163/169 manage image cropping/rebase logic

## Concepts
- live streaming backends
- audio/video configuration
- 画像クロッピング / image cropping
- FPS and audio rate settings

## Files
- `BENCHMARKS.md`
- `src/freefall/live/gemini.py`
- `src/freefall/live/openai.py`
- `src/freefall/live/qwen.py`

_Importance: 5 · Confidence: 1_
