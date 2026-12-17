---
type: FileRead
title: Read project-scope.ts
description: Examining project scope state management
resource: agentmemory://observation/obs_mun47ecp_cf87480e6ef8
tags: ["persistent state", "project scope", "localStorage", "atomic state", "fileread"]
timestamp: 2026-09-29T20:14:25.890528+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

The file defines how the application tracks which project the user is currently "viewing". It differentiates between a view state in localStorage and the durable active project in the database.

## Facts
- Uses a persistent atom via @/lib/persisted to store project scope in localStorage.
- Project scope key is 'hermes.desktop.projectScope'.
- ALL_PROJECTS constant is '__all_projects__'.
- Scope represents a "view state" to determine if the user is in a specific project or the overview.
- The module is intentionally dependency-light to allow synchronous resets by profile or gateway stores.

## Concepts
- persistent state
- project scope
- localStorage
- atomic state

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-scope.ts`

_Importance: 4 · Confidence: 1_
