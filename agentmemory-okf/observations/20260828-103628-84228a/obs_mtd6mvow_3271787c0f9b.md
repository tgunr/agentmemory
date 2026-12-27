---
type: FileRead
title: Read profile-switcher.tsx fleet dialogs and EditSoulDialog
description: Offset 560, limit 120 of the profile sidebar component
resource: agentmemory://observation/obs_mtd6mvow_3271787c0f9b
tags: ["React dialog components", "SOUL.md profile editing", "fleet-side dialog scoping", "profile roster management", "fileread"]
timestamp: 2026-08-28T16:45:03.341391+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

Read a section of profile-switcher.tsx showing fleet-scoped profile management dialogs and the EditSoulDialog component. EditSoulDialog enables in-app SOUL.md editing for sidebar profiles without opening the Manage overlay, fetching content on open and saving on submit. The fleet-side dialogs are scoped to the owning gateway and refresh the fleet roster on success.

## Facts
- File read: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx
- Lines 568-592 show fleet-side dialogs scoped to the at-rest square's owning gateway (RenameProfileDialog, DeleteProfileDialog, EditSoulDialog)
- EditSoulDialog component defined at line 602 with props: gatewayLabel, onClose, profileName, scope
- EditSoulDialog loads SOUL.md via getProfileSoul and saves via updateProfileSoul, using CodeEditor for editing
- Dialogs refresh the fleet roster (not active profile list) on success via refreshFleetRoster({ force: true })

## Concepts
- React dialog components
- SOUL.md profile editing
- fleet-side dialog scoping
- profile roster management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 4 · Confidence: 1_
