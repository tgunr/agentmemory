---
type: Search
title: Search for sidebar storage keys
description: Grep for sidebar filter and visibility storage constants
resource: agentmemory://observation/obs_mvwrj25n_e18cb4f778da
tags: ["persistent storage keys", "state management", "persistentAtom", "sidebar state", "search"]
timestamp: 2026-10-31T18:56:59.047033+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 4
confidence: 1
---
# Summary

The agent searched for specific sidebar storage keys to identify where sidebar state is persisted. The results show that these keys and their associated atoms are managed in the layout store.

## Facts
- Sidebar constants are defined in ~/.hermes/hermes-agent/apps/desktop/src/store/layout.ts
- SIDEBAR_STATUS_FILTER_STORAGE_KEY = 'hermes.desktop.sidebarStatusFilter'
- SIDEBAR_SHOW_ARCHIVED_STORAGE_KEY = 'hermes.desktop.sidebarShowArchived'
- SIDEBAR_PROJECT_FILTER_STORAGE_KEY = 'hermes.desktop.sidebarProjectFilter'
- SIDEBAR_PROFILE_FILTER_STORAGE_KEY = 'hermes.desktop.sidebarProfileFilter'
- $sidebarShowArchived is implemented using persistentAtom

## Concepts
- persistent storage keys
- state management
- persistentAtom
- sidebar state

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/layout.ts`

_Importance: 4 · Confidence: 1_
