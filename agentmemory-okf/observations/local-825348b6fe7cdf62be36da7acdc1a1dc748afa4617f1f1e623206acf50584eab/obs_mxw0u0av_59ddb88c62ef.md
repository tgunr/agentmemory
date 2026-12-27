---
type: FileRead
title: Read first_model.py — default model selection logic
description: src/freefall/first_model.py in the freefall project
resource: agentmemory://observation/obs_mxw0u0av_59ddb88c62ef
tags: ["model selection", "default provider", "Ollama vision models", "benchmark picks", "safety checks", "fileread"]
timestamp: 2026-12-20T15:49:04.903490+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Read the full first_model.py which implements the default model selection logic for the freefall project. It mirrors the app's ModelChoice.firstWorking (Swift) and defines static defaults, vision hints, cached benchmark picks, and a tiered selection priority from keyed providers down to a demo fallback.

## Facts
- File defines default model selection: picks from model_picks.json per provider (best overall, best value, best local), with safety checks
- Brain's default is safe best OpenRouter model (default_spec, Config.provider); no provider auto-selection without consent step
- CHATGPT_SPEC = "chatgpt:default", DEMO_SPEC = "fake:demo", LOCAL_DEFAULT = "qwen3-vl:4b-instruct"
- STATIC_DEFAULTS in Settings order: openrouter/claude-haiku-5.5, openai/gpt-6-luna, anthropic/claude-haiku-5-5, gemini/gemini-3.1-flash-lite, deepseek/deepseek-flash
- VISION_HINTS tuple lists Ollama model name substrings that accept images (qwen3-vl, llava, gemma3, etc.)
- picks() is lru_cached loader of model_picks.json from package resources, returns {} on failure
- _pick(vendor, kind, data) extracts a model dict from picks for a vendor/kind
- Selection priority: keyed providers with passing safety pick (cheapest first), then ChatGPT plan via Codex CLI, then other keyed providers, then Ollama vision model, then Demo fake:demo
- Slow checks (Codex status, Ollama list) only run when no key decides selection

## Concepts
- model selection
- default provider
- Ollama vision models
- benchmark picks
- safety checks

## Files
- `/Users/davec/Work/freefall/src/freefall/first_model.py`

_Importance: 5 · Confidence: 1_
