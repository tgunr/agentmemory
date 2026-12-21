---
type: FileRead
title: Read projects store state file
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts
resource: agentmemory://observation/obs_muo0mzar_eef0d087ba56
tags: ["nanostores atoms", "project state management", "JSON-RPC projects.* methods", "workspace groups", "Hermes desktop agent", "fileread"]
timestamp: 2026-09-30T11:22:20.592490+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Read the projects.ts store file which defines renderer-cached project state atoms for the Hermes desktop agent. The file establishes project membership as a single source of truth served by the backend's projects.* JSON-RPC methods, replacing cwd-derived membership. This matters for understanding how sessions are grouped by project in the sidebar and how repo/lane trees are managed.

## Facts
- File defines nanostores atoms for project state: $projects, $activeProjectId, $projectTree, $projectTreeLoading, $projectOwnerBySessionId, $projectsRpcAvailable
- Imports include @tanstack/react-query replaceEqualDeep, nanostores atom/computed, and internal modules for workspace-groups, hermes-gateway, desktop-fs, desktop-git, session-removal, profile, layout
- Projects state is served by live gateway's projects.* JSON-RPC methods wrapping per-profile projects.db store; sidebar groups sessions by project folder membership
- $projectOwnerBySessionId is a computed atom derived from $projectTree using projectOwnerBySessionId from workspace-groups
- $projectsRpcAvailable tracks whether connected backend supports projects.* JSON-RPC surface (null until first probe, true/false after)
- File content was truncated after line 90 ($reposScann...)

## Concepts
- nanostores atoms
- project state management
- JSON-RPC projects.* methods
- workspace groups
- Hermes desktop agent

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 5 · Confidence: 1_
