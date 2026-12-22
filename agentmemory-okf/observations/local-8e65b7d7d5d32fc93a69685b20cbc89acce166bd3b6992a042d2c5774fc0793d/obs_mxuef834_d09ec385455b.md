---
type: CommandRun
title: Read Hermes PopClip extension Config.plist
description: Terminal command printed extension metadata and option defaults via plistlib
resource: agentmemory://observation/obs_mxuef834_d09ec385455b
tags: ["PopClip extension", "plistlib", "Config.plist", "commandrun"]
timestamp: 2026-12-19T12:33:57.424699+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 4
confidence: 1
---
# Summary

A terminal command used Python plistlib to dump the Hermes PopClip extension's Config.plist, revealing its metadata, required entitlements, action script, and all user-configurable options with defaults. This captures the extension's configuration schema, including the default local API endpoint and secret apiKey field.

## Facts
- Command ran in /home/davec/.hermes/kanban/workspaces/t_cfb53eb2
- File read: Hermes.popclipext/Config.plist
- Extension name: Hermes, identifier: com.davec.popclip.hermes
- Action JavaScript file: hermes.js, entitlements: ['network']
- Default endpoint: http://127.0.0.1:8642, apiKey marked as secret with no default
- Options include conversation, mode (send), replyDisplay (bar), clipboardFallback (True), stripWhitespace (True), model, provider, timeoutSeconds
- Command exited 0, duration 205ms, no error

## Concepts
- PopClip extension
- plistlib
- Config.plist

## Files
- `/home/davec/.hermes/kanban/workspaces/t_cfb53eb2/Hermes.popclipext/Config.plist`

_Importance: 4 · Confidence: 1_
