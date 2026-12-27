---
type: Search
title: Search chat status indicators and project switcher refs
description: Searched desktop chat sidebar source for unread, needsInput, working, and projectSwitcher references
resource: agentmemory://observation/obs_mun4z6cu_4c34c16072dd
tags: ["TypeScript UI status indicators", "unread needsInput working counts", "projectSwitcher", "regex file search", "search"]
timestamp: 2026-09-29T20:36:01.900450+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 2
confidence: 1
---
# Summary

A search of the desktop app source looked for chat status badge methods and project switcher references. The visible grouped result shows profile-switcher.tsx assembling status indicators from summary counts, while the reported total is 13 matches. This helps locate UI logic for unread, needs-input, and working states in the chat sidebar.

## Facts
- search_files was run with output_mode content, context 2, path /Users/davec/.hermes/hermes-agent/apps/desktop/src, and pattern status\.unread|status\.needsInput|status\.working|projectSwitcher\.
- The tool reported total_count 13 and a path-grouped matches_text block.
- The visible matches were in /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx around lines 139-150.
- profile-switcher.tsx appends p.status.needsInput(summary.needsInputCount) when summary.needsInputCount is greater than 0, p.status.working(summary.workingCount) when summary.workingCount is greater than 0, and p.status.unread(summary.unreadCount) when summary.unreadCount is greater than 0.

## Concepts
- TypeScript UI status indicators
- unread needsInput working counts
- projectSwitcher
- regex file search

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 2 · Confidence: 1_
