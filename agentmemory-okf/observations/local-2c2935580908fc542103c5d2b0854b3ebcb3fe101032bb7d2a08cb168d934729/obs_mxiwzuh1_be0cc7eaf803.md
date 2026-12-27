---
type: file_edit
title: Added missing profile-move translation keys to session-actions-menu test mock
description: session-actions-menu.test.tsx projects locale mock
resource: agentmemory://observation/obs_mxiwzuh1_be0cc7eaf803
tags: ["i18n mock", "test locale fixtures", "file_edit"]
timestamp: 2026-12-11T11:40:38.533105+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

A test mock locale object was missing profile-related translation keys that the component now references. Added moveNoProfiles, movedToProfile, and moveToProfile entries to keep the test mock in sync with the component's i18n usage.

## Facts
- File edited: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx
- Added three locale entries: moveNoProfiles, movedToProfile, moveToProfile
- Existing moveNoProjects, movedTo, moveToProject entries retained
- Patch applied successfully with no lint errors

## Concepts
- i18n mock
- test locale fixtures

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx`

_Importance: 3 · Confidence: 1_
