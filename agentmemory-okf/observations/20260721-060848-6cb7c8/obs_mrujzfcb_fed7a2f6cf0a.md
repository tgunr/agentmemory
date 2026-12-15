---
type: FileRead
title: Read session slash commands
description: /Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands/session.ts
resource: agentmemory://observation/obs_mrujzfcb_fed7a2f6cf0a
tags: ["slash commands", "RPC pattern", "UI state management", "model switching", "fileread"]
timestamp: 2026-07-21T11:11:24.004061+00:00
source: agentmemory
session_id: 20260721_060848_6cb7c8
importance: 4
confidence: 1
---
# Summary

The file contains the implementation of slash commands related to session management, specifically for background tasks and model switching. It handles RPC calls to a gateway and updates the UI state/overlay for user feedback and confirmations.

## Facts
- Defines `sessionCommands` array of `SlashCommand` objects.
- Includes `background` command to launch background prompts via `prompt.background` RPC.
- Includes `model` command to change or show the AI model via `config.set` RPC.
- Implements logic to handle expensive model confirmation via `patchOverlayState`.
- Uses `TUI_SESSION_MODEL_FLAG` to strip session-specific flags from model strings.

## Concepts
- slash commands
- RPC pattern
- UI state management
- model switching

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands/session.ts`

_Importance: 4 · Confidence: 1_
