---
type: FileRead
title: Inspect SlashHandlerContext interface
description: grep search in app/interfaces.ts
resource: agentmemory://observation/obs_mvwizasj_cdd490574d1d
tags: ["TypeScript interface", "Command pattern", "Slash commands", "State management", "fileread"]
timestamp: 2026-10-31T14:57:40.190756+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 5
confidence: 1
---
# Summary

The user searched for the SlashHandlerContext interface definition to understand the available APIs for slash command handlers. This reveals the structure for interacting with the composer, gateway, local state, and session management.

## Facts
- SlashHandlerContext contains a composer object with methods: attachClipboardImage, attachImagePath, enqueue, openEditor, and setInput.
- composer.selection uses SelectionApi and composer.queueRef is a MutableRefObject of QueueItem[].
- context includes gateway (GatewayServices), local (catalog, history, warning, setCatalog), and session (closeSession) properties.

## Concepts
- TypeScript interface
- Command pattern
- Slash commands
- State management

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/interfaces.ts`

_Importance: 5 · Confidence: 1_
