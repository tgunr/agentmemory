---
type: CommandRun
title: Searched restart code in Freefall Swift sources and listed running processes
description: grep for Restart/restartBrain/restart in SettingsView.swift and AppState.swift; pgrep for Freefall processes
resource: agentmemory://observation/obs_mxxayfrq_9abc7127e1ee
tags: ["brain restart", "Freefall app", "Swift source code", "freefall.cli", "commandrun"]
timestamp: 2026-12-21T13:20:13.910043+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command searched two Swift source files for restart-related code and listed running Freefall processes. The grep found brain restart logic tied to key/model changes and sign-in flows in AppState.swift, plus a user-facing explanation in SettingsView.swift. Two Freefall processes are active: the bundled app and a CLI server running locally on port 8765.

## Facts
- SettingsView.swift line 235 documents that saving a key or changing the model restarts that brain, and keys go only to the brain process's environment on this Mac
- AppState.swift line 408 defines lazy var restartBrainForNewSignIn to restart the brain so its Codex app-server reads a new sign-in; replaced in tests
- AppState.swift line 828 states a key or model change restarts the brain so it picks them up
- AppState.swift line 843 handles case .restart; line 865 notes ChatGPT plan restarts through setUseChatGPTPlan
- Running processes: PID 17756 /Applications/Freefall.app/Contents/MacOS/Freefall; PID 20160 python -m freefall.cli serve --host 127.0.0.1 --port 8765 --app-provider kilo:kilo-auto/efficient --stt whisper:turbo --stt-language en

## Concepts
- brain restart
- Freefall app
- Swift source code
- freefall.cli

## Files
- `app/Sources/FreefallApp/SettingsView.swift`
- `app/Sources/FreefallApp/AppState.swift`

_Importance: 5 · Confidence: 1_
