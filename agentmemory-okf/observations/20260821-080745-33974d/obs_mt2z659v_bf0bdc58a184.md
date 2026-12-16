---
type: FileRead
title: Read slash command registry
description: Inspecting the central registry for slash commands in the UI TUI
resource: agentmemory://observation/obs_mt2z659v_bf0bdc58a184
tags: ["slash commands", "command registry pattern", "command aliases", "TypeScript", "fileread"]
timestamp: 2026-08-21T13:18:23.536939+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

The file defines how slash commands are collected and indexed within the UI TUI. It centralizes all available command modules and provides a lookup mechanism that accounts for command aliases.

## Facts
- The registry aggregates commands from various modules: core, debug, ops, session, setup, subscription, topup, and wake.
- Slash commands are stored in a constant array SLASH_COMMANDS.
- A Map named byName is used for efficient lookup, supporting command aliases.
- findSlashCommand performs a case-insensitive lookup.

## Concepts
- slash commands
- command registry pattern
- command aliases
- TypeScript

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/registry.ts`

_Importance: 4 · Confidence: 1_
