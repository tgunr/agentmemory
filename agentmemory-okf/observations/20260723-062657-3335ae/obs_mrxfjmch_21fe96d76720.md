---
type: FileRead
title: Read Profile Switcher Component
description: Inspecting UI implementation for profile selection
resource: agentmemory://observation/obs_mrxfjmch_21fe96d76720
tags: ["React components", "profile switching", "internationalization (i18n)", "gesture handling", "UI feedback patterns", "fileread"]
timestamp: 2026-07-23T11:30:26.650559+00:00
source: agentmemory
session_id: 20260723_062657_3335ae
importance: 3
confidence: 1
---
# Summary

The agent read the implementation of the profile switcher component to understand how profiles are rendered and interacted with. This provides insight into the UI patterns for profile management, including color coding and gesture handling.

## Facts
- The file contains `ProfileDropdown`, `ProfilePill`, and `ProfileSquare` components.
- `ProfileDropdown` uses a `Select` component to list profiles with color-coded initials.
- `ProfileSquare` supports gestures like "hard press" (LONG_PRESS_MS = 450) for color picking.
- Components use `useI18n` for internationalization and `Codicon` for iconography.
- `ProfileSquare` has visual feedback properties: `pulseFinished` and `pulseAttention`.

## Concepts
- React components
- profile switching
- internationalization (i18n)
- gesture handling
- UI feedback patterns

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 3 · Confidence: 1_
