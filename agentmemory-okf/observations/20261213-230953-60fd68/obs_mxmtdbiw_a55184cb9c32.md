---
type: Search
title: Search for bot movement patterns
description: Searching for 'moveTo' or 'section' patterns in bot-row.tsx
resource: agentmemory://observation/obs_mxmtdbiw_a55184cb9c32
tags: ["context menu", "drag and drop", "state management", "bot filing", "search"]
timestamp: 2026-12-14T05:10:13.400233+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

The search identified how bots are moved between sections in the desktop app. It reveals that movement logic is imported from './user-sections' and implemented via context menu items in the bot row component.

## Facts
- Found 95 matches for the pattern 'moveTo|section'
- bot-row.tsx imports 'moveBotsToSection' and 'moveGroupChatsToSection' from './user-sections'
- The component implements context menu items for filing bots into sections using 'moveBotsToSection'
- Bot membership is managed via a single 'sectionId' field in the bot's metadata

## Concepts
- context menu
- drag and drop
- state management
- bot filing

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots/bot-row.tsx`

_Importance: 4 · Confidence: 1_
