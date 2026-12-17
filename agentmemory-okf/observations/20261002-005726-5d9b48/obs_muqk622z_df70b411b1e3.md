---
type: Search
title: Search profile management logic
description: Searching for profile activation and selection patterns
resource: agentmemory://observation/obs_muqk622z_df70b411b1e3
tags: ["profile selection", "state management", "conditional rendering", "default profile logic", "search"]
timestamp: 2026-10-02T06:04:35.721521+00:00
source: agentmemory
session_id: 20261002_005726_5d9b48
importance: 5
confidence: 1
---
# Summary

The search identifies how profiles are selected, identified as default, and rendered in the UI. This provides context for how the application manages active profile states and the distinction between canonical IDs and display names.

## Facts
- Found 87 matches for patterns: setActiveProfile, selectProfile, is_default, active
- In index.tsx, profile selection is managed via setSelectedName and comparison with selected?.name
- is_default property determines menu item options and distinguishes default profiles
- RenameProfileDialog tracks isDefault via pendingRename?.is_default

## Concepts
- profile selection
- state management
- conditional rendering
- default profile logic

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/profiles/index.tsx`

_Importance: 5 · Confidence: 1_
