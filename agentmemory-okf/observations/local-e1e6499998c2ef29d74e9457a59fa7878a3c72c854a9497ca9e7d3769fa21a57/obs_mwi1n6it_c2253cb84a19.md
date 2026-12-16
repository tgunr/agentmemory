---
type: discovery
title: Inspect Hermes Desktop Environment
description: System diagnostics for Hermes processes, installation, and preferences
resource: agentmemory://observation/obs_mwi1n6it_c2253cb84a19
tags: ["macOS process management", "Electron-like multi-process architecture", "custom URI schemes", "macOS app bundle", "discovery"]
timestamp: 2026-11-15T16:23:17.106674+00:00
source: agentmemory
session_id: local-e1e6499998c2ef29d74e9457a59fa7878a3c72c854a9497ca9e7d3769fa21a57
importance: 3
confidence: 1
---
# Summary

Executed a diagnostic command sequence to verify the running state of the Hermes desktop application. The output confirms active processes, their specific types (Renderer, Network, etc.), and the installation path within the user's hermes-agent directory.

## Facts
- Hermes is running from /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- Multiple sub-processes are active: main process, GPU process, Network Service, Renderer, and Audio Service
- The application uses a custom scheme: hermes-media
- UI preferences are stored in /Users/davec/.hermes/ui-preferences.json

## Concepts
- macOS process management
- Electron-like multi-process architecture
- custom URI schemes
- macOS app bundle

## Files
- `/Users/davec/.hermes/ui-preferences.json`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`

_Importance: 3 · Confidence: 1_
