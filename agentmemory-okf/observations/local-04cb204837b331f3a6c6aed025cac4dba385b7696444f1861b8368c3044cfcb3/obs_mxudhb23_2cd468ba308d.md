---
type: FileRead
title: Read Hermes PopClip extension Config.plist
description: Extension configuration file at /home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/Config.plist
resource: agentmemory://observation/obs_mxudhb23_2cd468ba308d
tags: ["PopClip extension", "Config.plist", "Property list configuration", "macOS keychain secret storage", "fileread"]
timestamp: 2026-12-19T12:07:34.971148+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 3
confidence: 1
---
# Summary

Read the Hermes PopClip extension's Config.plist, which defines the extension metadata, user-configurable options (API endpoint, API key, clipboard fallback behavior), and the JavaScript action file. The configuration reveals the extension connects to a local Hermes API server and stores sensitive credentials in the macOS keychain rather than the bundle.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/Config.plist
- Extension name: Hermes, identifier: com.davec.popclip.hermes
- Purpose: Send selected text or clipboard to Hermes as chat content
- Requires macOS 13.5+, PopClip version 5992, network entitlement
- Configurable options: endpoint (default http://127.0.0.1:8642), apiKey (secret stored in keychain), clipboardFallback (default true)
- Action executes hermes.js JavaScript file
- File size: 2377 bytes, 86 lines, read successful with no errors

## Concepts
- PopClip extension
- Config.plist
- Property list configuration
- macOS keychain secret storage

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/Config.plist`

_Importance: 3 · Confidence: 1_
