---
type: FileRead
title: Read src/freefall/live/__init__.py live mode backend module
description: Terminal cat of the live package init showing backend factory and vendor routing
resource: agentmemory://observation/obs_mxw44csh_fa8df5ceeef7
tags: ["Live mode backend factory", "Vendor fallback routing", "Dynamic module import", "fileread"]
timestamp: 2026-12-20T17:21:06.497500+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Read the live package __init__.py which implements the live mode backend factory. It routes live specs to vendor-specific modules via dynamic import, defines a default Gemini Live backend, and provides same-company fallback chains so the app never switches providers mid-session.

## Facts
- File path: src/freefall/live/__init__.py
- DEFAULT_LIVE = "gemini-live:gemini-live-1"
- LIVE_VENDORS maps prefixes to modules: gemini-live/gemini/gemini-duplex -> gemini; openai-realtime/realtime/openai -> openai; qwen/qwen-omni/dashscope -> qwen; fake -> fake
- make_backend() splits spec via split_spec, dynamic imports "{__name__}.{mod}", calls module.create(model, config, **kw)
- FALLBACKS defines per-vendor/model fallback chains, e.g. gemini/gemini-live-1 falls back to gemini-live:gemini-4-live
- fallbacks() returns tuple of specs to try after the primary spec fails to connect
- __all__ exports: LIVE_PROMPT, TOOLS, LiveAgent, LiveBackend, LiveEvent, Usage, PRICES, PER_MINUTE, Found, ProviderGrounder, Resolver, match_ax, make_backend, fallbacks, DEFAULT_LIVE

## Concepts
- Live mode backend factory
- Vendor fallback routing
- Dynamic module import

## Files
- `src/freefall/live/__init__.py`

_Importance: 5 · Confidence: 1_
