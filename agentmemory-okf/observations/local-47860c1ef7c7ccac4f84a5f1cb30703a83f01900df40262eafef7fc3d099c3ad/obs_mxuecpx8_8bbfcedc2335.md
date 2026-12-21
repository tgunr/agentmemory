---
type: FileRead
title: Read Hermes PopClip extension Config.plist
description: Hermes.popclipext configuration for PopClip extension
resource: agentmemory://observation/obs_mxuecpx8_8bbfcedc2335
tags: ["PopClip extension configuration", "plist file format", "Hermes API integration", "fileread"]
timestamp: 2026-12-19T12:32:00.572359+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 4
confidence: 1
---
# Summary

Read the Config.plist for the Hermes PopClip extension. The file defines extension metadata, required versions, network entitlement, and user-configurable options including the Hermes API endpoint, API key stored in the keychain, optional conversation session key, and send/ask behavior mode.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/Config.plist
- Extension name: Hermes, identifier: com.davec.popclip.hermes
- Description: Send selected text or clipboard to Hermes as chat content
- Requires macOS 13.5 and PopClip version 5992; has network entitlement
- Options include endpoint (default http://127.0.0.1:8642), apiKey (secret in keychain), conversation session key, and mode (send/ask)
- Mode values: send (hand text without waiting) and ask (wait for reply, show in PopClip)

## Concepts
- PopClip extension configuration
- plist file format
- Hermes API integration

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/Config.plist`

_Importance: 4 · Confidence: 1_
