---
type: FileRead
title: Desktop git IPC type definitions and connection registry state
description: Inspected global.d.ts git API surface and connection-registry-state.ts
resource: agentmemory://observation/obs_muo2ol4v_0de8b510bca0
tags: ["TypeScript IPC definitions", "git worktree", "connection registry", "nanostores", "fileread"]
timestamp: 2026-09-30T12:19:34.779970+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

Read two files to understand the desktop git API type surface and the connection registry state management. The global.d.ts declares comprehensive git worktree/branch/review IPC methods, while connection-registry-state.ts manages registry topology detection used for owner routing.

## Facts
- src/global.d.ts defines HermesGitWorktree, HermesGitBranch, HermesGitBaseBranch, HermesRepoStatus, and HermesReviewScope-related desktop IPC methods under window.hermesDesktop.
- Git IPC methods include worktreeList/worktreeAdd/worktreeRemove, branchSwitch, branchList, baseBranchList, repoStatus, fileDiff, and a review object with list/diff/stage/unstage/revert.
- src/store/connection-registry-state.ts exports $connectionsRegistry nanostore atom holding DesktopConnectionsRegistry | null.
- registryConnectionKind(connectionId) looks up a connection's kind in the registry.
- hasRegistryTopology() returns true when registry is non-null or window.hermesDesktop.connections.list exists; only older Desktops without registry capability are legacy.

## Concepts
- TypeScript IPC definitions
- git worktree
- connection registry
- nanostores

## Files
- `src/global.d.ts`
- `src/store/connection-registry-state.ts`

_Importance: 3 · Confidence: 1_
