---
type: FileRead
title: Read tests/test_first_model.py lines 60-200: model pick/vision tests
description: Inspecting model-selection test assertions in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxw0vuen_66a8a3b8fa2b
tags: ["model picking and fallback logic", "static defaults vs measured safe order", "vision model hints", "environment variable fixtures", "app bundle asset embedding", "Swift model choice UI", "fileread"]
timestamp: 2026-12-20T15:50:30.575019+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

Read the middle section of the first-model test suite covering model picking, fallbacks, vision detection, and app/bundle consistency. The assertions encode a deliberate design: a brain started without an explicit provider must never silently switch companies, and static defaults/vision hints must stay in sync between Python logic, launch scripts, and the Swift app.

## Facts
- Tests verify first_model.pick fallbacks: with key presets and candidate lists (llama3:8b, qwen3-vl:4b-instruct), it returns ollama:qwen3-vl:4b-instruct or fake:demo; a text-only model cannot see and falls back to fake:demo
- When no model is safe (measured_safe_order == []), first_model.default_model returns the static default anthropic/claude-haiku-5.5; first_model.default_spec({}) == "openrouter:anthropic/claude-haiku-5.5"
- vision_model prefers qwen3-vl:4b-instruct, qwen2.5vl:7b, or ahmadwaqar/holo-3.1:4b-q4 and returns None when given only text models (e.g. llama3:8b plus empty string)
- App consistency test: BRAIN_LAUNCH text must contain vendor/defaultModel lines matching first_model.STATIC_DEFAULTS, and Swift MODEL_CHOICE static let visionHints must equal first_model.VISION_HINTS
- app/scripts/bundle.sh references ../src/freefall/model_picks.json so the app bundle carries the picks file
- Fixtures: empty_config writes an empty config.toml in tmp_path; no_keys deletes OPENROUTER_API_KEY, GEMINI_API_KEY, GOOGLE_API_KEY, OPENAI_API_KEY, ANTHROPIC_API_KEY, DEEPSEEK_API_KEY, CLAUDE_API_KEY, AI_GATEWAY_API_KEY, FREEFALL_PROVIDER
- test_a_brain_started_without_a_provider_never_picks_a_company: the Windows client starts serve with no --provider and has no consent step yet, so an OpenAI key, ChatGPT sign-in or pulled Ollama model must not move the brain to that company; it stays on the default and says so (output truncated)

## Concepts
- model picking and fallback logic
- static defaults vs measured safe order
- vision model hints
- environment variable fixtures
- app bundle asset embedding
- Swift model choice UI

## Files
- `tests/test_first_model.py`
- `app/scripts/bundle.sh`

_Importance: 4 · Confidence: 1_
