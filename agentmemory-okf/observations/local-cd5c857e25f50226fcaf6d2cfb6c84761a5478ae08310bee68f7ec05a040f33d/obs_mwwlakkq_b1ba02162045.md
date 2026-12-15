---
type: FileRead
title: Read ProjectDialog test file
description: Inspecting unit tests for project dialog component
resource: agentmemory://observation/obs_mwwlakkq_b1ba02162045
tags: ["Vitest", "React Testing Library", "Nanostores", "Unit Testing", "Mocking", "fileread"]
timestamp: 2026-11-25T20:42:07.658674+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 1
---
# Summary

The user read the first 110 lines of the ProjectDialog test file. This reveals how the dialog's state is mocked using Nanostores atoms and how i18n and project stores are handled in tests.

## Facts
- File: app/chat/sidebar/project-dialog.test.tsx
- Testing framework: Vitest and React Testing Library
- Uses Nanostores for state management
- Mocks include @/i18n, @/store/projects, @/store/notifications, and @/lib/project-idea-templates
- The test uses vi.hoisted to recreate Nanostores atoms ($projectDialog, $newProjectDropPlacement) to match application behavior

## Concepts
- Vitest
- React Testing Library
- Nanostores
- Unit Testing
- Mocking

## Files
- `apps/desktop/src/app/chat/sidebar/project-dialog.test.tsx`

_Importance: 3 · Confidence: 1_
