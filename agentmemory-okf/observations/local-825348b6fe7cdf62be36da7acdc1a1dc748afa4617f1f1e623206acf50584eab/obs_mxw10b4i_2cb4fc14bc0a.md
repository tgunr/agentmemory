---
type: FileRead
title: Read BrainLaunchTests.swift and DisclosureTests.swift headers
description: Terminal sed command in /Users/davec/Work/freefall/app
resource: agentmemory://observation/obs_mxw10b4i_2cb4fc14bc0a
tags: ["Swift Testing framework", "BrainLaunch provider spec", "API key management", "keychain integration", "child environment variable filtering", "fileread"]
timestamp: 2026-12-20T15:53:58.866580+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

Read the head of two Swift test files to inspect test coverage for FreefallCore's BrainLaunch module. The tests verify provider spec string generation, per-provider API key accounts, which keys reach a brain subprocess, and environment filtering behavior where only keychain-stored keys are injected while inherited keys are stripped.

## Facts
- Command read first 40 lines of Tests/FreefallCoreTests/BrainLaunchTests.swift and first 100 lines of Tests/FreefallCoreTests/DisclosureTests.swift
- BrainLaunchTests uses Swift Testing framework (@Suite, @Test, #expect) with @testable import FreefallCore
- Tests cover BrainLaunch.spec(provider:model:), BrainLaunch.keyAccounts, BrainLaunch.brainKeyAccounts(provider:liveProvider:), and BrainLaunch.childEnvironment(base:keys:)
- Supported providers in tests: OpenRouter, Anthropic, Local, Demo, openai, DeepSeek
- keyAccounts expects [OPENROUTER_API_KEY, OPENAI_API_KEY, ANTHROPIC_API_KEY, GEMINI_API_KEY, DEEPSEEK_API_KEY]
- childEnvironment keeps keychain-saved keys, strips inherited model keys, preserves FREEFALL_* settings like FREEFALL_DEXTER_KEY and FREEFALL_PROVIDER
- Synthetic test key used: sk-or-v1- + 16 x characters, marked as built at runtime

## Concepts
- Swift Testing framework
- BrainLaunch provider spec
- API key management
- keychain integration
- child environment variable filtering

## Files
- `Tests/FreefallCoreTests/BrainLaunchTests.swift`
- `Tests/FreefallCoreTests/DisclosureTests.swift`

_Importance: 4 · Confidence: 1_
