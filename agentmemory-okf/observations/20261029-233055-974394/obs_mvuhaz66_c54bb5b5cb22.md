---
type: file_edit
title: Added project move profile i18n type fields
description: Edited /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types_projects.ts to add translation type entries for profile move actions.
resource: agentmemory://observation/obs_mvuhaz66_c54bb5b5cb22
tags: ["TypeScript i18n type definitions", "translation message interface", "profile move actions", "file_edit"]
timestamp: 2026-10-30T04:35:13.416236+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 2
confidence: 1
---
# Summary

The edit extended the i18n type definitions for project move actions by adding fields for moving to a profile, the moved-to-profile message, and the no-profiles case. This keeps TypeScript translation keys consistent with the app's move/profile UI behavior.

## Facts
- Patch succeeded on /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types_projects.ts.
- Added moveToProfile: string after moveNoProjects.
- Added movedToProfile: (name: string) => string.
- Added moveNoProfiles: string after the movedToProfile entry.

## Concepts
- TypeScript i18n type definitions
- translation message interface
- profile move actions

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types_projects.ts`

_Importance: 2 · Confidence: 1_
