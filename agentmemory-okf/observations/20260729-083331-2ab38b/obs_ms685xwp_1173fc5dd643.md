---
type: Search
title: Ripgrep search in profile-switcher.tsx returned no matches
description: Searched for attention/profile-related terms in desktop chat sidebar
resource: agentmemory://observation/obs_ms685xwp_1173fc5dd643
tags: ["ripgrep search", "profile switcher", "event state tracking", "search"]
timestamp: 2026-07-29T15:13:46.712181+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 2
confidence: 1
---
# Summary

A ripgrep search was run against profile-switcher.tsx looking for terms related to unread state, attention, pulse, and profile lifecycle events. The search returned no matches, suggesting these terms are not present in the file or may live elsewhere in the codebase.

## Facts
- Command: rg -n "unreadFinished|attention|pulse|profileFinished|profileAttention" apps/desktop/src/app/chat/sidebar/profile-switcher.tsx
- Search output was empty (no matches found)
- Exit code: 0, no error reported
- Working directory: ~/.hermes/hermes-agent

## Concepts
- ripgrep search
- profile switcher
- event state tracking

## Files
- `apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 2 · Confidence: 1_
