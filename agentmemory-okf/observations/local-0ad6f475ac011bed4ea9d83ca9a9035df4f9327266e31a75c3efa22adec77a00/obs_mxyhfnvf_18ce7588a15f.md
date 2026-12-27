---
type: FileRead
title: Read PortalCreateProjectDialog component (first 120 lines)
description: React dialog for creating projects in Hermes desktop agent portal
resource: agentmemory://observation/obs_mxyhfnvf_18ce7588a15f
tags: ["React hooks", "nanostores", "portal project management", "fileread"]
timestamp: 2026-12-22T09:09:21.435702+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 3
confidence: 1
---
# Summary

Read the first 120 lines of the PortalCreateProjectDialog React component. It implements a modal for creating new projects with name/folder inputs, validation (max length, duplicates), and two creation flows. Output was truncated mid-handleSubmit.

## Facts
- File: ~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/portal/portal-create-project-dialog.tsx
- Component: PortalCreateProjectDialog, exported function component
- Two flows: Flow A creates project and moves a chat; Flow B creates empty project under agent
- State: name, folder, pickingFolder, submitting; validation for too long and duplicate names
- Uses nanostores ($portalCreateProjectDialog, $portalAgentProjects, etc.), i18n, and dialog UI primitives
- Folder picked via pickProjectFolder(activeRequest.owner); toast with Undo on creation

## Concepts
- React hooks
- nanostores
- portal project management

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/portal/portal-create-project-dialog.tsx`

_Importance: 3 · Confidence: 1_
