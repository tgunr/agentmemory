---
type: CommandRun
title: Explored desktop app test files and project store navigation code
description: Ran ls and grep in ~/.hermes/hermes-agent/apps/desktop to locate store tests and goToProject references
resource: agentmemory://observation/obs_muo0ms0l_c0ddaf3cb1bf
tags: ["project navigation", "Zustand store", "desktop app tests", "goToProject", "commandrun"]
timestamp: 2026-09-30T11:22:11.154399+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Investigated the desktop app's store test coverage and located project navigation logic. Confirmed sidebar and store test files exist, and found the goToProject function definition plus a related comment about one-keystroke project creation in the projects store.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop
- src/store contains test files including active-work.test.ts, agent-notices.test.ts, coding-status.test.ts, and others
- src/app/chat/sidebar contains test files including chat-sidebar.integration.test.tsx, project-dialog.test.tsx, session-row.test.tsx, and others
- goToProject(id: string, options?: { newSession?: boolean }): void is defined at src/store/projects.ts line 121
- Comment at src/store/projects.ts line 1548 describes a one-keystroke new project pattern referencing goToProject
- grep searched for goToProject, $projectTree, openProjectCreate, $projectTreeLoading, projectTreeError in src/store/projects.ts
- Command exit code was 0

## Concepts
- project navigation
- Zustand store
- desktop app tests
- goToProject

## Files
- `src/store/projects.ts`
- `src/store/active-work.test.ts`
- `src/app/chat/sidebar/project-dialog.test.tsx`
- `src/app/chat/sidebar/chat-sidebar.integration.test.tsx`

_Importance: 5 · Confidence: 1_
