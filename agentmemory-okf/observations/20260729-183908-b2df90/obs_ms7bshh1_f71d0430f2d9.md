---
type: FileRead
title: Read createProject implementation in projects.ts
description: Lines 640-720 of desktop app store file
resource: agentmemory://observation/obs_ms7bshh1_f71d0430f2d9
tags: ["optimistic UI updates", "RPC gateway request", "project store state management", "CreateProjectInput", "fileread"]
timestamp: 2026-07-30T09:43:03.535253+00:00
source: agentmemory
session_id: 20260729_183908_b2df90
importance: 5
confidence: 1
---
# Summary

Read the createProject function and related helpers from the desktop app's projects store. The function performs an RPC call to create a project, applies the result optimistically to both the project list and tree store, handles backend version mismatches, and triggers reconciliation of project counts and repos.

## Facts
- File path: ~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts
- reconcileProjects() triggers refreshProjects() and refreshProjectTree()
- projectInfoToTreeNode() maps ProjectInfo to SidebarProjectTree as optimistic stub
- createProject() calls gatewayRequest('projects.create', ...) with name, folders, primary_path, slug, description, icon, color, board_slug, use
- Handles missing RPC method by setting $projectsRpcAvailable to false and throwing projectsStaleBackendError()
- On success, adds created project to $projects list and $projectTree tree if not already present
- Optionally writes project idea and sets $activeProjectId if input.use is true
- Calls setSidebarAgentsGrouped(true) and reconcileProjects() after creation

## Concepts
- optimistic UI updates
- RPC gateway request
- project store state management
- CreateProjectInput

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 5 · Confidence: 1_
