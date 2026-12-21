---
type: FileRead
title: Read BrainLaunch.swift provider configuration
description: Terminal sed command read first 120 lines of app/Sources/FreefallCore/BrainLaunch.swift in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxw1wbbl_3c00aa7309af
tags: ["Swift enum/struct", "Brain launch configuration", "Provider settings", "API key management", "fileread"]
timestamp: 2026-12-20T16:18:52.113774+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 4
confidence: 1
---
# Summary

Read the first 120 lines of BrainLaunch.swift to understand how the app configures AI brain providers. The file defines provider metadata, settings change logic, and effective input mode resolution including consent handling for Drive mode and dry-run behavior for scripted providers.

## Facts
- Command: cd /Users/davec/Work/freefall; sed -n 1,120p app/Sources/FreefallCore/BrainLaunch.swift
- Status: ok, no error, duration 204ms
- File defines public enum BrainLaunch with Provider struct (name, vendor, keyAccount, defaultModel, keyHint, scripted)
- SettingsChange enum: nothing, reconnect, restart based on brainRunning and sessionOpen state
- effectiveMode() handles scripted/demo providers, drive consent fallback to background
- Providers listed: OpenRouter, OpenAI, Anthropic, Gemini, DeepSeek, Kilo, Local (ollama)
- Local provider entry was truncated at keyAccount field

## Concepts
- Swift enum/struct
- Brain launch configuration
- Provider settings
- API key management

## Files
- `app/Sources/FreefallCore/BrainLaunch.swift`

_Importance: 4 · Confidence: 1_
