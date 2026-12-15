---
type: FileRead
title: Read ProjectOverviewRow Component
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/overview-row.tsx
resource: agentmemory://observation/obs_mwvb8oj9_c5ce125bacbd
tags: ["React component", "i18n", "Session management", "Sidebar navigation", "Path resolution", "fileread"]
timestamp: 2026-11-24T23:12:57.141764+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 3
confidence: 1
---
# Summary

The agent read the implementation of the ProjectOverviewRow component to understand how project sessions are displayed, expanded, and how session paths are determined in the sidebar.

## Facts
- Component implements ProjectOverviewRow for displaying project sessions in the sidebar.
- Handles session expansion, filtering (excludeProjectSessions), and pagination (useRevealedRows).
- Logic exists to resolve newSessionPath for path-less explicit projects using repo roots.
- Uses useI18n for localization and useStore for global sidebar state.

## Concepts
- React component
- i18n
- Session management
- Sidebar navigation
- Path resolution

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/overview-row.tsx`

_Importance: 3 · Confidence: 1_
