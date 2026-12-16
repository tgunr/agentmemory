---
type: FileRead
title: Read projects store implementation
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts
resource: agentmemory://observation/obs_mun47ecn_7464563abea8
tags: ["nanostores", "JSON-RPC", "state management", "computed atoms", "fileread"]
timestamp: 2026-09-29T20:14:25.890543+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 5
confidence: 1
---
# Summary

The file defines the global state for projects within the desktop application using nanostores. It manages project trees, active project IDs, and links sessions to their respective projects via RPC-provided data.

## Facts
- Uses nanostores for state management ($projects, $activeProjectId, $projectTree).
- Project data is served via live gateway JSON-RPC methods (projects.*).
- $projectTree is the authoritative source for project membership.
- $projectOwnerBySessionId is a computed atom derived from $projectTree.
- Includes mechanisms to detect RPC availability ($projectsRpcAvailable) and scanning state ($reposScanning).

## Concepts
- nanostores
- JSON-RPC
- state management
- computed atoms

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 5 · Confidence: 1_
