---
type: Search
title: Search for profile.default pattern
description: Searching keybind actions for profile configuration
resource: agentmemory://observation/obs_muqjxgnz_93c6630d2440
tags: ["keybindings", "profile management", "keyboard mnemonics", "macOS key restrictions", "search"]
timestamp: 2026-10-02T05:57:54.716424+00:00
source: agentmemory
session_id: 20261002_005726_5d9b48
importance: 4
confidence: 1
---
# Summary

The search identified how the default profile is triggered via keybindings. It confirms that 'profile.default' is assigned the 'mod+d' shortcut within the keybind action definitions.

## Facts
- Found 14 matches for 'profile.default' in the workspace.
- In actions.ts, 'profile.default' is mapped to the 'mod+d' key combination.
- Profile slots 1-9 use ⌘1-⌘9; slots 10-18 use ⌘⌥1-⌘⌥9.
- The default profile uses a two-key mnemonic ⌘D because ⌘` is reserved by macOS.

## Concepts
- keybindings
- profile management
- keyboard mnemonics
- macOS key restrictions

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/keybinds/actions.ts`

_Importance: 4 · Confidence: 1_
