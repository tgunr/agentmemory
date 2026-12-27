---
type: FileRead
title: Read BrainLaunch.swift core launch logic
description: Pure logic for starting the local brain from the app
resource: agentmemory://observation/obs_mxw0t769_c1e76cfa27c0
tags: ["Swift", "brain launch", "provider spec", "settings change", "input mode", "dry run", "fileread"]
timestamp: 2026-12-20T15:48:27.153620+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Read the core BrainLaunch module defining provider specs, settings-change behavior, and effective input-mode resolution. The file is truncated mid-list, so one additional provider entry is not fully visible.

## Facts
- File path: /Users/davec/Work/freefall/app/Sources/FreefallCore/BrainLaunch.swift
- Process execution lives in FreefallClient/BrainProcess.swift; this file holds pure launch logic
- Provider struct fields: name, vendor, keyAccount (Keychain account = env var name), defaultModel, keyHint; scripted is true when vendor == "fake"
- SettingsChange enum cases: nothing, reconnect, restart; settingsChange(brainRunning, sessionOpen) returns restart if brainRunning, else reconnect if sessionOpen else nothing
- effectiveMode(requested, provider name, driveConsent): scripted providers return dryRun unless requested is guide; drive without consent becomes background
- Providers include OpenRouter, OpenAI, Anthropic, Gemini, DeepSeek, Local (ollama, no key), plus a truncated entry beginning "Pr"

## Concepts
- Swift
- brain launch
- provider spec
- settings change
- input mode
- dry run

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallCore/BrainLaunch.swift`

_Importance: 5 · Confidence: 1_
