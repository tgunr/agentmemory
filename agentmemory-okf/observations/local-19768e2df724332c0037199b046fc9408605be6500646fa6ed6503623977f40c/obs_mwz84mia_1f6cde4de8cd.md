---
type: FileRead
title: Read Desktop Theme Context
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/themes/context.tsx
resource: agentmemory://observation/obs_mwz84mia_1f6cde4de8cd
tags: ["React Context", "CSS Custom Properties", "Tailwind CSS", "Theme Persistence", "Per-profile settings", "fileread"]
timestamp: 2026-11-27T16:56:53.746578+00:00
source: agentmemory
session_id: local-19768e2df724332c0037199b046fc9408605be6500646fa6ed6503623977f40c
importance: 5
confidence: 1
---
# Summary

The agent read the implementation of the desktop theme context to understand how appearance, skins, and profiles are managed and persisted. This is crucial for understanding the styling architecture and how theme changes propagate through the application.

## Facts
- Theme context applies active theme as CSS custom properties on :root for Tailwind compatibility.
- Supports two independent dimensions: Mode (light/dark/system) and Skin (accent).
- Uses localStorage keys: SKIN_KEY, MODE_KEY, PROFILE_SKINS_KEY, PROFILE_MODES_KEY, and LAST_PROFILE_KEY.
- Implements per-profile theme inheritance, falling back to a global skin if no profile assignment exists.
- Integrates with backend-sync for theme persistence and user-themes for custom themes.

## Concepts
- React Context
- CSS Custom Properties
- Tailwind CSS
- Theme Persistence
- Per-profile settings

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/themes/context.tsx`

_Importance: 5 · Confidence: 1_
