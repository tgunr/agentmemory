---
type: conversation
title: OpenAI API key prompt despite Kilo provider configured
description: Freefall app running outdated binary without Kilo support
resource: agentmemory://observation/obs_mxw1xnug_ac4a21ddfcff
tags: ["Kilo provider", "provider fallback mechanism", "API key configuration", "Freefall app", "conversation"]
timestamp: 2026-12-20T16:19:55Z
source: agentmemory
session_id: hermes-8d61a657f951e84d2bd873f37329e6890d42a65f54c1f4d97a6fd940e8c965ed
importance: 5
confidence: 1
---
# Summary

User asked why an OpenAI API key is needed when using Kilo (mistakenly called Pelo). The running Freefall binary predates Kilo support, so the configured Kilo provider is unrecognized and silently falls back to OpenRouter, which then prompts for OpenAI as a fallback. A freshly built app with Kilo support exists at app/build/Freefall.app and should replace the outdated /Applications/Freefall.app.

## Facts
- defaults read ai.freefall.app shows provider = Kilo, model = kilo-auto/efficient
- Keychain has KILO_API_KEY and OPENAI_API_KEY saved, OPENROUTER_API_KEY missing
- Running /Applications/Freefall.app (built Dec 17 00:34) contains no Kilo provider or KILO_API_KEY string
- Kilo support exists only in uncommitted changes on branch compatible (BrainLaunch.swift + src/freefall/providers/kilo.py)
- BrainLaunch.provider(named:) falls back to providers[0] = OpenRouter for unknown provider names
- ModelChoice.offer prompts "Use OpenAI" when OpenRouter key missing, as a one-click fallback not a requirement
- Live process launched with --app-provider openrouter:kilo-auto/efficient confirming fallback behavior
- OPENAI_API_KEY is used for push-to-talk STT and safety checker, falling back to offline without it
- Fix: use app/build/Freefall.app (built today 10:02, contains KILO_API_KEY) instead of /Applications/Freefall.app
- ~/Library/Application Support/Freefall/brain.json points to repo .venv containing kilo.py

## Concepts
- Kilo provider
- provider fallback mechanism
- API key configuration
- Freefall app

## Files
- `/Applications/Freefall.app`
- `app/build/Freefall.app`
- `app/Sources/FreefallCore/BrainLaunch.swift`
- `app/Sources/FreefallCore/ModelChoice.swift`
- `src/freefall/providers/kilo.py`
- `~/Library/Application Support/Freefall/brain.json`

_Importance: 5 · Confidence: 1_
