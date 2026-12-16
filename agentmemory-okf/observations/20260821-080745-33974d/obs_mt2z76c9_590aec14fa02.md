---
type: FileRead
title: Read core slash command implementation
description: Exploring /Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands/core.ts
resource: agentmemory://observation/obs_mt2z76c9_590aec14fa02
tags: ["slash commands", "TUI (Terminal User Interface)", "terminal keybindings", "OSC52 clipboard", "state management", "fileread"]
timestamp: 2026-08-21T13:19:11.572154+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

The agent is inspecting the core implementation of slash commands within the Hermes TUI. This file appears to be a central hub for handling command-line style inputs within the terminal interface, managing state via uiStore and overlayStore.

## Facts
- The file defines core logic for slash commands in the TUI.
- It imports various gateway types, including Config, Session, and SystemBattery responses.
- Contains a utility function `flagFromArg` for parsing 'on', 'off', or 'toggle' arguments.
- Integrates with clipboard (OSC52) and terminal keybinding configurations.

## Concepts
- slash commands
- TUI (Terminal User Interface)
- terminal keybindings
- OSC52 clipboard
- state management

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands/core.ts`

_Importance: 4 · Confidence: 1_
