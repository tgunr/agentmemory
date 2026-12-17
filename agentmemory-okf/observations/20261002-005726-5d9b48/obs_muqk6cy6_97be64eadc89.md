---
type: FileRead
title: Read Profile Index Component
description: /app/profiles/index.tsx
resource: agentmemory://observation/obs_muqk6cy6_97be64eadc89
tags: ["React component pattern", "Conditional rendering", "Profile management UI", "Dialog-based workflows", "fileread"]
timestamp: 2026-10-02T06:04:49.803440+00:00
source: agentmemory
session_id: 20261002_005726_5d9b48
importance: 3
confidence: 1
---
# Summary

The agent read a portion of the profiles index file to understand the UI implementation for profile management, including renaming, creation, and deletion workflows.

## Facts
- The component renders a list of profiles using ProfileRow.
- The default profile can be renamed but the canonical ID remains "default".
- Provides dialogs for renaming (RenameProfileDialog), creating (CreateProfileDialog), and deleting (DeleteProfileDialog) profiles.
- Uses a selection pattern where selecting a profile displays its details in ProfileDetail.

## Concepts
- React component pattern
- Conditional rendering
- Profile management UI
- Dialog-based workflows

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/profiles/index.tsx`

_Importance: 3 · Confidence: 1_
