---
type: CommandRun
title: Inspect project-menu.test.tsx mock setup
description: Viewed lines 80-120 of the test file
resource: agentmemory://observation/obs_mxhr9t6h_82cb345fe3dc
tags: ["Vitest mocking", "nanostores", "React component testing", "プロジェクトストアモック", "commandrun"]
timestamp: 2026-12-10T16:12:39.545888+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

The agent inspected lines 80-120 of project-menu.test.tsx to review the Vitest mock configuration for the projects store. The file mocks '@/store/projects' using nanostores atoms and vi.fn() implementations for all project management operations, then defines test fixture data including a project labeled 'Test D'. This is routine test file inspection to understand existing mocking patterns.

## Facts
- Command: sed -n '80,120p' apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx | cat -n
- File path: apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx
- Mocks '@/store/projects' with nanostores atom $projectTree initialized to empty array
- Mocked functions: archiveProject, copyPath, deleteProject, openProjectAddFolder, openProjectRename, revealPath, setActiveProject, setProjectAppearance, setProjectParent
- Test project object defined with id 'p1', label 'Test D', path '/repo', color null, icon null, isAuto false
- Exit code 0, no error, duration 161ms

## Concepts
- Vitest mocking
- nanostores
- React component testing
- プロジェクトストアモック

## Files
- `apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx`

_Importance: 3 · Confidence: 1_
