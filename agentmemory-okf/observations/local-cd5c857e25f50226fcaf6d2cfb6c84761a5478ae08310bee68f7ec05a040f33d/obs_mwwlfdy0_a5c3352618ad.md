---
type: FileRead
title: Examine ProjectMenu test file
description: Reading lines 80-200 of project-menu.test.tsx
resource: agentmemory://observation/obs_mwwlfdy0_a5c3352618ad
tags: ["Vitest", "React Testing Library", "Radix UI", "Unit Testing", "Undo pattern", "fileread"]
timestamp: 2026-11-25T20:45:52.344276+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 1
---
# Summary

The user read a portion of the ProjectMenu test file to understand the existing test coverage for project menu interactions, specifically how popovers are triggered and how the 'Undo' toast works for auto projects.

## Facts
- The test file uses Vitest (vi.fn()) and React Testing Library (render, screen, fireEvent).
- Tests cover 'ProjectMenu' behavior including popover triggering and 'Undo' functionality for auto projects.
- There is a specific test case for hiding an auto project which requires an 'Undo' toast to restore the project via 'restoreAutoProject'.
- The component interaction involves Radix UI primitives (PopoverAnchor, DropdownMenuTrigger).
- A test case exists to ensure 'Reveal' is disabled for projects on different gateways.

## Concepts
- Vitest
- React Testing Library
- Radix UI
- Unit Testing
- Undo pattern

## Files
- `/Users/davec/.hermes/cache/scratch/nest-verify/apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx`

_Importance: 3 · Confidence: 1_
