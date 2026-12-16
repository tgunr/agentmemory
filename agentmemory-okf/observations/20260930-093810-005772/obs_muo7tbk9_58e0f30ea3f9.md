---
type: Search
title: Search for project scope constants
description: Searching for ALL_PROJECTS and NO_PROJECT_ID patterns
resource: agentmemory://observation/obs_muo7tbk9_58e0f30ea3f9
tags: ["persistent state", "project scope", "view state management", "localStorage", "search"]
timestamp: 2026-09-30T14:43:13.721597+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

The search identified how the application manages project visibility and switching. The project scope is a lightweight, persistent view state that determines whether the user is in a general overview or a specific project context.

## Facts
- Found 22 matches for the pattern.
- ALL_PROJECTS is defined as the string '__all_projects__'.
- $projectScope is a persistentAtom using the key 'hermes.desktop.projectScope'.
- The scope manages the view state for project selection in the sidebar via localStorage.
- exitProjectScope() resets the scope to ALL_PROJECTS.

## Concepts
- persistent state
- project scope
- view state management
- localStorage

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-scope.ts`

_Importance: 5 · Confidence: 1_
