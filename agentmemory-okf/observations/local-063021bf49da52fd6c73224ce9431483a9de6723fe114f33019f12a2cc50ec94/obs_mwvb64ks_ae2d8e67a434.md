---
type: FileRead
title: Read workspace-groups.ts
description: Examining SidebarProjectTree interface definition
resource: agentmemory://observation/obs_mwvb64ks_ae2d8e67a434
tags: ["TypeScript interface", "Sidebar Project Tree", "Workspace management", "fileread"]
timestamp: 2026-11-24T23:10:57.964530+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 3
confidence: 1
---
# Summary

The agent read a segment of workspace-groups.ts to understand the structure of the SidebarProjectTree interface. This interface defines how projects are represented in the sidebar, including metadata for tokens, cost, and session previews.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts
- SidebarProjectTree interface includes id, label, path, color, icon, archived, isAuto, isNoProject, repos, sessionCount, totalTokens, totalCostUsd, lastActive, previewSessions, and session IDs.
- isNoProject represents a synthetic "Home" bucket for sessions without an assigned project.
- isAuto indicates a git repo root promoted automatically rather than a user-created entry.

## Concepts
- TypeScript interface
- Sidebar Project Tree
- Workspace management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`

_Importance: 3 · Confidence: 1_
