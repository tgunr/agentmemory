---
type: Search
title: Found '/profile' slash command definition in desktop-slash-commands.ts
description: Searched for pattern 'profile' in the slash commands registry file
resource: agentmemory://observation/obs_muqjx4ac_0c2e3109b7a6
tags: ["slash command registration", "Hermes profile switching", "search"]
timestamp: 2026-10-02T05:57:38.671879+00:00
source: agentmemory
session_id: 20261002_005726_5d9b48
importance: 4
confidence: 1
---
# Summary

A file search for "profile" in the desktop slash commands registry located the /profile slash command definition at line 212, which switches the active Hermes profile, and confirmed 'profile' as a valid command option at line 70. This establishes how profile switching is registered in the Hermes desktop application.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts
- Line 70: 'profile' is listed as a valid command option
- Line 212: { name: '/profile', description: 'Switch the active Hermes profile', surface: action('profile') } defines the slash command
- Total matches found: 14

## Concepts
- slash command registration
- Hermes profile switching

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 4 · Confidence: 1_
