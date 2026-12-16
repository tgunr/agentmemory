---
type: Search
title: Search for project and session management files
description: Scanning desktop app source for project-related logic
resource: agentmemory://observation/obs_mun478q7_d77a5fae7130
tags: ["project management", "session management", "state management", "React hooks", "workspace sessions", "search"]
timestamp: 2026-09-29T20:14:18.604344+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

The search was performed to identify how projects and sessions are represented and managed in the desktop application. The results reveal a structured approach with centralized stores and various React hooks for session actions and sidebar UI components.

## Facts
- Found 40 files matching patterns related to projects, sessions, and project scoping.
- Project state appears to be managed in `src/store/projects.ts`.
- Session logic is distributed across `src/app/session/hooks/` and `src/app/chat/sidebar/`.

## Concepts
- project management
- session management
- state management
- React hooks
- workspace sessions

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dialog.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-scope.ts`

_Importance: 4 · Confidence: 1_
