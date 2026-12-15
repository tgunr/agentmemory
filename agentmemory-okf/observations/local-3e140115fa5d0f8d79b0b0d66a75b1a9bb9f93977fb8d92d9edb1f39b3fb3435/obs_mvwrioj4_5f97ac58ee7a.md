---
type: Search
title: Search for profileFilter usage
description: Grep results for 'profileFilter' in desktop application source
resource: agentmemory://observation/obs_mvwrioj4_5f97ac58ee7a
tags: ["state management", "profile filtering", "React component logic", "useStore hook", "search"]
timestamp: 2026-10-31T18:56:41.382010+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 3
confidence: 1
---
# Summary

The agent searched for all occurrences of 'profileFilter' to understand how profile filtering is implemented in the UI. The results show it is a store-driven state used to filter sidebar items and menu options.

## Facts
- profileFilter is managed via a store hook: useStore($sidebarProfileFilter)
- Usage found in ./app/chat/sidebar/index.tsx and ./app/chat/sidebar/filter-menu.tsx
- The filter affects visibility logic in the sidebar and menu based on session profile normalization

## Concepts
- state management
- profile filtering
- React component logic
- useStore hook

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/filter-menu.tsx`

_Importance: 3 · Confidence: 1_
