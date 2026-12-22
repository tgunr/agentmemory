---
type: FileRead
title: Read src/freefall/live/__init__.py live backend module
description: Terminal sed command displayed first 80 lines of the live mode package init
resource: agentmemory://observation/obs_mxxbweb2_48a72a62e4df
tags: ["live mode backend", "vendor fallback chain", "dynamic module import", "realtime session", "fileread"]
timestamp: 2026-12-21T13:46:38.318143+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Read the live mode package init to understand how Freefall selects and falls back between realtime voice+screen backend providers. The module maps vendor specs to provider modules, dynamically imports them, and defines same-company fallback chains for when a chosen Live model cannot connect.

## Facts
- File path: src/freefall/live/__init__.py in /Users/davec/Work/freefall
- DEFAULT_LIVE = "gemini-live:gemini-live-1"
- LIVE_VENDORS maps vendor prefixes to provider modules: gemini-live/gemini->gemini, gemini-duplex->interactions, openai-realtime/realtime/openai->openai, qwen/qwen-omni/dashscope->qwen, fake->fake
- make_backend() dynamically imports "{__name__}.{mod}" and calls module.create(model, config, **kw)
- FALLBACKS dict defines per-(vendor, model) fallback chains that stay within the same company/protocol family
- Fallbacks example: ("gemini", "gemini-live-1") -> ("gemini-live:gemini-4-live",)

## Concepts
- live mode backend
- vendor fallback chain
- dynamic module import
- realtime session

## Files
- `src/freefall/live/__init__.py`

_Importance: 5 · Confidence: 1_
