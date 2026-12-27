---
type: Search
title: Search for openrouter/vercel/deepseek vendor references across Swift and Rust
description: Grep in app/Sources and clients/core/src for provider vendor strings
resource: agentmemory://observation/obs_mxw0t47x_cff38083acb7
tags: ["provider vendor mapping", "OpenRouter", "DeepSeek", "Vercel", "search"]
timestamp: 2026-12-20T15:48:23.325965+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

Searched both Swift and Rust codebases for provider vendor string references to understand how OpenRouter, DeepSeek, and Vercel are defined and mapped across KeyCheck, Disclosure, BrainLaunch, ModelPicks, and disclosure.rs. Results confirm parallel implementations in Swift and Rust with consistent vendor identifiers.

## Facts
- KeyCheck.swift defines routes for OpenRouter (https://openrouter.ai/api/v1/key) and DeepSeek (https://api.deepseek.com/models)
- Disclosure.swift (Swift) maps vendor strings "openrouter", "deepseek", "vercel" to display names OpenRouter, DeepSeek, Vercel
- BrainLaunch.swift defines Provider entries for OpenRouter (keyAccount OPENROUTER_API_KEY) and DeepSeek (keyAccount DEEPSEEK_API_KEY)
- ModelPicks.swift references picks by brain vendor including "openrouter"
- disclosure.rs (Rust) mirrors the Swift Disclosure mappings for "openrouter", "deepseek", "vercel"

## Concepts
- provider vendor mapping
- OpenRouter
- DeepSeek
- Vercel

## Files
- `app/Sources/FreefallCore/KeyCheck.swift`
- `app/Sources/FreefallCore/Disclosure.swift`
- `app/Sources/FreefallCore/ModelPicks.swift`
- `app/Sources/FreefallCore/BrainLaunch.swift`
- `clients/core/src/disclosure.rs`

_Importance: 3 · Confidence: 1_
