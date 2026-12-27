---
type: FileRead
title: Read FreefallCore ModelChoice.swift model selection logic
description: Post-tool-call output showing successful file read with truncated Swift content
resource: agentmemory://observation/obs_mxw2skfs_34e84ebc0f17
tags: ["Swift enum and struct model selection logic", "provider API key validation and fallback UX", "Demo model scripted vs real model gating", "fileread"]
timestamp: 2026-12-20T16:43:56.920162+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

The agent read ModelChoice.swift, which encapsulates pure UI/logic for handling when the selected model cannot perform real work. The file defines demo notices, an Offer struct for provider-switch suggestions, and functions to detect unusable models (Demo scripted or missing API key) and propose alternatives including ChatGPT plan integration. This is relevant context for understanding Freefall's model fallback and onboarding UX.

## Facts
- Tool: read_file on /Users/davec/Work/freefall/app/Sources/FreefallCore/ModelChoice.swift
- Status: ok, duration 77ms, no error
- File contains public enum ModelChoice with demoNotice static string
- Offer struct has provider (String?), title, note fields and is Equatable, Sendable
- needsRealModel(provider:keySaved:) returns true for scripted Demo provider or unsaved key
- offer(provider:chatgpt:keySaved:) prioritizes ChatGPT plan sign-in, then saved-key provider, then Settings fallback
- Content was truncated mid-file at line ~61 referencing default provider selection

## Concepts
- Swift enum and struct model selection logic
- provider API key validation and fallback UX
- Demo model scripted vs real model gating

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallCore/ModelChoice.swift`

_Importance: 4 · Confidence: 1_
