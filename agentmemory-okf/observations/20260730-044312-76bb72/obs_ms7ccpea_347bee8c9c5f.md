---
type: Search
title: Grep profile references in ProfileSwitcher.tsx
description: Inspected Hermes web component profile-switching logic
resource: agentmemory://observation/obs_ms7ccpea_347bee8c9c5f
tags: ["React profile switcher", "profile scope", "search"]
timestamp: 2026-07-30T09:58:46.927151+00:00
source: agentmemory
session_id: 20260730_044312_76bb72
importance: 3
confidence: 1
---
# Summary

The grep located the profile-switching component and confirmed how it resolves the managed profile and conditionally renders. It also shows the component depends on useProfileScope and hides itself when only one profile exists.

## Facts
- File: /Users/davec/.hermes/hermes-agent/web/src/components/ProfileSwitcher.tsx
- Matched lines include 15, 16, 19, 31, 33, 34, 35, 63, 65, and 69
- Component uses useProfileScope() and returns null when fewer than 2 profiles exist
- Component tracks managed profile, current profile, and whether an alternate profile is selected
- Profile selection is used with fetchJSON ?profile= injection

## Concepts
- React profile switcher
- profile scope

## Files
- `/Users/davec/.hermes/hermes-agent/web/src/components/ProfileSwitcher.tsx`

_Importance: 3 · Confidence: 1_
