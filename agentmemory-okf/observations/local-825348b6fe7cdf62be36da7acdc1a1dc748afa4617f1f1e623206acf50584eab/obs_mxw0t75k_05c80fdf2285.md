---
type: FileRead
title: Read Disclosure.swift — data-recipient disclosure logic
description: FreefallCore enum mapping brain vendors/models to companies data is sent to
resource: agentmemory://observation/obs_mxw0t75k_05c80fdf2285
tags: ["data disclosure", "privacy", "vendor mapping", "Swift enum", "fileread"]
timestamp: 2026-12-20T15:48:27.128280+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Read the core Disclosure enum that maps brain vendors and routed model ids to the companies receiving user data, used consistently across onboarding, popover, and menu bar. Includes company/vendor lookup, model-company lookup, and planner recipient naming; remainder of file (no-send specs) was truncated.

## Facts
- File: /Users/davec/Work/freefall/app/Sources/FreefallCore/Disclosure.swift
- Public enum Disclosure centralizes wording about what data Freefall sends and to whom
- company(vendor:) maps vendor prefixes (openrouter, openai, anthropic, gemini, deepseek, qwen, etc.) to a company name; returns nil for local/no-network vendors
- modelCompany(_:) extracts company from a routed model id prefix (e.g. google/gemini-3.1-flash-lite -> Google)
- plannerName(provider:model:) returns recipient display string, e.g. "OpenAI" or "OpenRouter (Google model)"
- Additional members exist for offline/no-send specs (scripted fakes, local speech, loopback Whisper, push-to-talk off) but output was truncated

## Concepts
- data disclosure
- privacy
- vendor mapping
- Swift enum

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallCore/Disclosure.swift`

_Importance: 5 · Confidence: 1_
