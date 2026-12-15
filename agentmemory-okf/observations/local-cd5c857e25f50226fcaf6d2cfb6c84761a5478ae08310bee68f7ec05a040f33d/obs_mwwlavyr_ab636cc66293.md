---
type: file_edit
title: Update ProjectDialog tests
description: Adding support for project nesting and tree state in Vitest
resource: agentmemory://observation/obs_mwwlavyr_ab636cc66293
tags: ["Vitest", "React Testing Library", "atom state mocking", "component testing", "file_edit"]
timestamp: 2026-11-25T20:42:22.419071+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The user updated the ProjectDialog test suite to handle project hierarchy. This includes mocking the project tree state and adding tests to verify that new projects are correctly assigned to parent projects or created at the top level.

## Facts
- Added `noParent` and `parentLabel` localization strings to `project-dialog.test.tsx`
- Updated `vi.hoisted` to include `$projectTree` atom
- Extended `$projectDialog` atom mock to include `$projectTree` state
- Added `$projectScope` and `ALL_PROJECTS` imports for testing project hierarchy
- Added two new test cases: nesting a new project under an existing one and creating a top-level project

## Concepts
- Vitest
- React Testing Library
- atom state mocking
- component testing

## Files
- `app/chat/sidebar/project-dialog.test.tsx`

_Importance: 5 · Confidence: 1_
