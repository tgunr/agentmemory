---
type: FileRead
title: Read BrainProcess.swift first 130 lines
description: Terminal: sed -n '1,130p' app/Sources/FreefallClient/BrainProcess.swift
resource: agentmemory://observation/obs_mxxawphf_91175fdfd0b6
tags: ["BrainProcess lifecycle management", "Swift Process and Pipe IPC", "Keychain key handling for child processes", "Log rotation BrainLogs", "Port fallback strategy", "fileread"]
timestamp: 2026-12-21T13:18:53.187548+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Read the first 130 lines of BrainProcess.swift, which defines the BrainProcess class responsible for starting, stopping, and managing the local Freefall brain subprocess. Key details include key handling via Keychain only at startup, log rotation to brain.log through brain.3.log, port fallback behavior across 10 ports, and thread-safe owner token access via NSLock. This is core infrastructure for how the app launches and communicates with its local brain.

## Facts
- File path: app/Sources/FreefallClient/BrainProcess.swift
- Public final class BrainProcess manages the local brain process lifecycle
- Public enum Outcome has cases: alreadyRunning, started, failed(String)
- Keys come via environment variables for child process only; read from Keychain only at start or self-check
- Logs go to ~/Library/Logs/Freefall/brain.log with rotation brain.1.log through brain.3.log via BrainLogs
- Child process exits when app stdin closes, preventing stale keys after crash
- owner is protected by NSLock tokenLock; holds (token, host, port, requested)
- fallbackPorts = 10 (tries 8766 to 8775 when default 8765 is held)
- startTimeout default = 25 seconds
- Install config read from ~/Library/Application Support/Freefall/brain.json via readInstall()
- defaultLogURL uses ~/Library/Logs/Freefall/brain.log
- isFreefallBrain is a test-overridable closure (host:port) -> Bool
- DispatchQueue label: ai.freefall.brain

## Concepts
- BrainProcess lifecycle management
- Swift Process and Pipe IPC
- Keychain key handling for child processes
- Log rotation BrainLogs
- Port fallback strategy

## Files
- `app/Sources/FreefallClient/BrainProcess.swift`

_Importance: 5 · Confidence: 1_
