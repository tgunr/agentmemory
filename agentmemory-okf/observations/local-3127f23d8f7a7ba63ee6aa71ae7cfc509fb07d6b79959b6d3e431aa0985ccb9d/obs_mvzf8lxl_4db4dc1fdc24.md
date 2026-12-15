---
type: CommandRun
title: List Apple Reminders lists
description: Querying system Reminders via AppleScript
resource: agentmemory://observation/obs_mvzf8lxl_4db4dc1fdc24
tags: ["AppleScript", "macOS automation", "Reminders API", "commandrun"]
timestamp: 2026-11-02T15:36:14.598700+00:00
source: agentmemory
session_id: local-3127f23d8f7a7ba63ee6aa71ae7cfc509fb07d6b79959b6d3e431aa0985ccb9d
importance: 2
confidence: 0.9
---
# Summary

The user ran an AppleScript command via the terminal to enumerate all list names within the macOS Reminders application. This provides visibility into existing reminder categories on the host system.

## Facts
- Command executed: osascript -e 'tell application \"Reminders\" to get name of every list'
- Retrieved lists: Shopping list, Hardware List, Shop, Ranch, Reminders, Lowe’s, gCodeGen, Systems, Trip, Hermes Unfinished, Deck: CTC Business, Deck: Ranch, CTC, House, Costco, AppExpose

## Concepts
- AppleScript
- macOS automation
- Reminders API

_Importance: 2 · Confidence: 0.9_
