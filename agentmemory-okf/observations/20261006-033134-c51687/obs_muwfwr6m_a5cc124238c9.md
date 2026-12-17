---
type: FileRead
title: Read projects store implementation
description: Exploring the Nanostores state management for project data
resource: agentmemory://observation/obs_muwfwr6m_a5cc124238c9
tags: ["Nanostores", "JSON-RPC", "state management", "computed atoms", "fileread"]
timestamp: 2026-10-06T08:52:00.282179+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 5
confidence: 1
---
# Summary

The file defines the core client-side state for projects using Nanostores. It manages the project tree, active project selection, and handles RPC availability checks for the backend project API.

## Facts
- $projects stores an array of ProjectInfo.
- $projectTree stores a SidebarProjectTree structure representing the project/repo/lane hierarchy.
- $projectOwnerBySessionId is a computed atom derived from $projectTree.
- $projectsRpcAvailable tracks whether the backend supports the required projects.* JSON-RPC methods.
- State is served via live gateway JSON-RPC methods wrapping a projects.db store.

## Concepts
- Nanostores
- JSON-RPC
- state management
- computed atoms

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 5 · Confidence: 1_
