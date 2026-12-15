---
type: FileRead
title: Read slash command implementations
description: /app/session/hooks/use-prompt-actions/slash.ts
resource: agentmemory://observation/obs_muqjxlu6_efc4444c2169
tags: ["slash commands", "session management", "RPC pattern", "profile switching", "fileread"]
timestamp: 2026-10-02T05:58:01.419795+00:00
source: agentmemory
session_id: 20261002_005726_5d9b48
importance: 5
confidence: 1
---
# Summary

The file contains the implementation of slash commands (e.g., /profile, /skin, /title) used in the chat interface. It reveals how the application manages session profiles, theme skins, and session titling through specific RPC calls and state management.

## Facts
- /profile <name> updates $newChatProfile and ensures the gateway profile via ensureGatewayProfile()
- Profile changes affect new chats and empty drafts, not existing threads
- /skin command handles theme changes via handleSkinCommand and notifies user
- /title <name> uses gateway's session.title RPC rather than REST renameSession to avoid 404s on runtime IDs

## Concepts
- slash commands
- session management
- RPC pattern
- profile switching

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts`

_Importance: 5 · Confidence: 1_
