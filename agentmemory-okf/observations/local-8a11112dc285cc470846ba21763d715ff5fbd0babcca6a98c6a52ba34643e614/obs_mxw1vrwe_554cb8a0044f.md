---
type: FileRead
title: Read ModelChoice.swift domain logic
description: post_tool_call hook for read_file on /Users/davec/Work/freefall/app/Sources/FreefallCore/ModelChoice.swift
resource: agentmemory://observation/obs_mxw1vrwe_554cb8a0044f
tags: ["Swift enum", "model provider selection", "API key management", "demo mode fallback", "fileread"]
timestamp: 2026-12-20T16:18:26.942637+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 3
confidence: 1
---
# Summary

The agent read ModelChoice.swift, which contains the core logic for detecting when the selected AI model cannot perform real work (Demo model or missing API key) and generating user-facing offers to switch to a working provider. This reveals how Freefall handles model fallback and key onboarding.

## Facts
- Tool read_file completed successfully (status: ok, duration: 14ms)
- File path: /Users/davec/Work/freefall/app/Sources/FreefallCore/ModelChoice.swift
- File defines public enum ModelChoice with demoNotice string, Offer struct (provider, title, note), needsRealModel(provider:keySaved:) function, and offer(provider:chatgpt:keySaved:) function
- needsRealModel returns true for scripted Demo provider or when provider key is not saved
- offer() prioritizes ChatGPT plan sign-in, then any provider with saved key, then falls back to Settings prompt
- Task ID: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614

## Concepts
- Swift enum
- model provider selection
- API key management
- demo mode fallback

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallCore/ModelChoice.swift`

_Importance: 3 · Confidence: 1_
