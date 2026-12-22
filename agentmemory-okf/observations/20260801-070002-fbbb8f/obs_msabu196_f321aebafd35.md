---
type: CommandRun
title: Grep search for project scope references in sidebar component
description: Searched index.tsx for enterProject, exitProjectScope, $projectScope, ALL_PROJECTS
resource: agentmemory://observation/obs_msabu196_f321aebafd35
tags: ["project scope management", "sidebar navigation", "React state store", "commandrun"]
timestamp: 2026-08-01T12:07:34.359513+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 3
confidence: 1
---
# Summary

A grep command searched the sidebar index.tsx file for project scope management references. The search found imports of $projectScope, ALL_PROJECTS, enterProject, and exitProjectScope at lines 70-77, with usage throughout the component including project switcher logic (lines 649-801) and UI event handlers (lines 1344-1436). This reveals how project scoping is managed in the chat sidebar.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx
- Line 70: $projectScope imported
- Line 75: ALL_PROJECTS imported
- Line 76: enterProject imported
- Line 77: exitProjectScope imported
- Line 326: const projectScope = useStore($projectScope)
- Lines 649-801: projectScope used in project switcher logic and scope exit conditions
- Line 825: enterProject(id) called
- Lines 1344, 1356, 1436: exitProjectScope used as onExitScope handler and click handler

## Concepts
- project scope management
- sidebar navigation
- React state store

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 3 · Confidence: 1_
