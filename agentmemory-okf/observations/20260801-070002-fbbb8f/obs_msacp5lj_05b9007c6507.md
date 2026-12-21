---
type: CommandRun
title: Found onNewSessionInWorkspace prop usages in sidebar component
description: grep search in /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx
resource: agentmemory://observation/obs_msacp5lj_05b9007c6507
tags: ["React props", "TypeScript callback types", "workspace session management", "commandrun"]
timestamp: 2026-08-01T12:31:46.323965+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 4
confidence: 1
---
# Summary

A grep command located all occurrences of the onNewSessionInWorkspace callback prop in the chat sidebar component. The prop is typed as accepting an optional path string and returning void, and is used to trigger new session creation in a workspace, passed to StartWorkButton and conditionally forwarded to child components.

## Facts
- onNewSessionInWorkspace typed as (path: null | string) => void at line 236
- Destructured from component props at line 253
- Passed to StartWorkButton at line 1338 with repoPath={enteredProject.path}
- Called directly with null argument at line 1379
- Conditionally passed as undefined when showAllProfiles is true at line 1427

## Concepts
- React props
- TypeScript callback types
- workspace session management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 4 · Confidence: 1_
