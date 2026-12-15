---
type: discovery
title: Analyze Sidebar Filters and LevelDB Storage
description: Investigating frontend state atoms and local storage persistence
resource: agentmemory://observation/obs_mvwriy5u_32fbf0e5ff2a
tags: ["persistentAtom", "LevelDB", "state management", "sidebar filters", "discovery"]
timestamp: 2026-10-31T18:56:53.867695+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 5
confidence: 1
---
# Summary

The agent inspected the implementation of sidebar filters in the desktop application's store and attempted to verify their persistence by searching the local LevelDB storage. This helps bridge the gap between application code and the actual data stored on disk.

## Facts
- layout.ts defines sidebar filters using persistentAtom: $sidebarProjectFilter, $sidebarProfileFilter, and $sidebarPrFilter.
- Filters use specific storage keys like SIDEBAR_PROJECT_FILTER_STORAGE_KEY.
- The agent attempted to scan LevelDB files in ~/Library/Application Support/Hermes/Local Storage/leveldb for specific filter keys.
- The Python script scan for LevelDB keys returned no direct matches in the grep output provided.

## Concepts
- persistentAtom
- LevelDB
- state management
- sidebar filters

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/layout.ts`
- `~/Library/Application Support/Hermes/Local Storage/leveldb`

_Importance: 5 · Confidence: 1_
