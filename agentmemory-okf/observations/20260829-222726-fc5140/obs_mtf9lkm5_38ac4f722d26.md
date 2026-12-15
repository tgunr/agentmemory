---
type: Search
title: Search for active desktop profile management
description: Searching dist directory for profile-related functions
resource: agentmemory://observation/obs_mtf9lkm5_38ac4f722d26
tags: ["profile management", "IPC registry", "filesystem persistence", "backend teardown", "search"]
timestamp: 2026-08-30T03:43:33.530046+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 6
confidence: 1
---
# Summary

The search identified how the desktop application manages user profiles via file system operations. This logic is critical for determining file paths (e.g., plugin roots) and managing state transitions during backend teardowns or renames.

## Facts
- Found 96 matches for profile management patterns in the desktop build.
- Functions identified: readActiveDesktopProfile, writeActiveDesktopProfile, and primaryProfileKey.
- The profile mechanism is used to determine base directories for plugins and handle teardown/rollback during backend renames.
- The 'default' profile is a fallback used when no specific profile is active.

## Concepts
- profile management
- IPC registry
- filesystem persistence
- backend teardown

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets/profile-Cypx57HN.js`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 6 · Confidence: 1_
