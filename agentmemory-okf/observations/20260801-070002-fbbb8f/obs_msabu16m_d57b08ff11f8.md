---
type: Search
title: Project scope state management in projects.ts store
description: grep for enterProject, exitProjectScope, $projectScope, ALL_PROJECTS
resource: agentmemory://observation/obs_msabu16m_d57b08ff11f8
tags: ["project scope management", "persistent atom state", "project switcher", "search"]
timestamp: 2026-08-01T12:07:34.267155+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 5
confidence: 1
---
# Summary

A terminal grep searched the projects.ts store file for project scope-related symbols. The results reveal that project scope is managed via a persistent atom ($projectScope) where ALL_PROJECTS ('__all_projects__') represents no specific project, and enterProject/exitProjectScope toggle between a specific project ID and the all-projects scope.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts
- ALL_PROJECTS constant = '__all_projects__' (line 145)
- $projectScope is a persistentAtom initialized to ALL_PROJECTS (line 149)
- enterProject(id) sets $projectScope to the given id (line 157-158)
- exitProjectScope() resets $projectScope to ALL_PROJECTS (line 168-169)
- The "active project" is represented by the $projectScope atom (line 210)
- Functions called at lines 187, 216, 224, 375-376, 1193, 1205

## Concepts
- project scope management
- persistent atom state
- project switcher

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 5 · Confidence: 1_
