---
type: CommandRun
title: Inspected SidebarProjectTree interface and projects store functions
description: grep on workspace-groups.ts and projects.ts in hermes-agent desktop app
resource: agentmemory://observation/obs_muo1beqw_f7aba862b9a2
tags: ["TypeScript interface", "sidebar project tree", "projects store", "gateway profile", "commandrun"]
timestamp: 2026-09-30T11:41:20.357846+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Ran grep commands to locate the SidebarProjectTree TypeScript interface definition and key functions in the projects store. Found the interface in workspace-groups.ts describing project tree nodes with metadata like session count, tokens, cost, and last active timestamp. Found writableProjectProfile, projectParams, and activeProjectsContext in projects.ts which manage profile-scoped project access and gateway connection state.

## Facts
- SidebarProjectTree interface defined at line 54 of src/app/chat/sidebar/projects/workspace-groups.ts
- SidebarProjectTree fields: id, label, path, color?, icon?, archived?, isAuto?, isNoProject?, repos, sessionCount, totalTokens?, totalCostUsd?, lastActive?, previewSessions?
- writableProjectProfile() at line 307 of src/store/projects.ts normalizes the active gateway profile key and throws if profile is missing or ALL_PROFILES
- activeProjectsContext() at line 351 of src/store/projects.ts returns { gateway, profile } after ensuring gateway connection is open
- projectParams() at line 317 merges profile into request params for project API calls

## Concepts
- TypeScript interface
- sidebar project tree
- projects store
- gateway profile

## Files
- `src/app/chat/sidebar/projects/workspace-groups.ts`
- `src/store/projects.ts`

_Importance: 5 · Confidence: 1_
