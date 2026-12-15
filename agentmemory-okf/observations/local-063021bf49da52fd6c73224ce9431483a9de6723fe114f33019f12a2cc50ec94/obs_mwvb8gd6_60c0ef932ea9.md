---
type: FileRead
title: Read Sidebar Index Component
description: Examining project model derivation in sidebar
resource: agentmemory://observation/obs_mwvb8gd6_60c0ef932ea9
tags: ["React useMemo", "data normalization", "UI state derivation", "deduplication", "fileread"]
timestamp: 2026-11-24T23:12:46.554970+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 3
confidence: 1
---
# Summary

The agent read a portion of the sidebar implementation to understand how the project tree is processed and displayed. This reveals the logic for filtering, labeling, and sorting projects in the UI.

## Facts
- The `projectModel` is a memoized `SidebarProjectTree[]` derived from `projectTree`.
- The derivation involves filtering visible projects, mapping them to include translated labels for "Home", ordering repos, and excluding hidden sessions.
- Projects are deduped by ID to handle backend merge edge cases like path-casing differences.
- The final list is ordered using `orderProjectsByIds` with `projectOrderIds` to apply user-defined manual drag-order.

## Concepts
- React useMemo
- data normalization
- UI state derivation
- deduplication

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 3 · Confidence: 1_
