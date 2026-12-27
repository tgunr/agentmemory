---
type: FileRead
title: Inspect projects.ts and connections.ts exports
description: Reading project store functions and connection store public API
resource: agentmemory://observation/obs_muo1nazq_7862e936cd80
tags: ["project scope", "connection registry", "Nanostores atoms", "fileread"]
timestamp: 2026-09-30T11:50:35.358930+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

Inspected the project store's enter/goTo/setActive functions and the connection store's exported API surface. These are the hooks used to switch project scope and manage connection selection.

## Facts
- enterProject(id) sets $projectScope, records feature use, and calls setActiveProject for ids starting with 'p_'
- projectRootCwd(project) returns project.path or first repo with a path, trimmed
- goToProject(id, {newSession}) sets grouped sidebar mode, enters project; with newSession starts a work session at project root or a detached draft
- setActiveProject(id) calls gateway 'projects.set_active' and sets $activeProjectId
- ProjectDialogState has modes 'add-folder' | 'create' | 'rename' with optional projectId/name
- connections.ts exports $connectionsRegistry, $activeConnectionId, $hasMultipleConnections, $pendingConnectionId, _resetConnectionsForTests, setConnectionsRegistry, refreshConnectionsRegistry, initializeConnectionsRegistry, SelectConnectionOptions, selectConnection

## Concepts
- project scope
- connection registry
- Nanostores atoms

## Files
- `src/store/projects.ts`
- `src/store/connections.ts`

_Importance: 3 · Confidence: 1_
