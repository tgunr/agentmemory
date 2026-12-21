---
type: Search
title: Locate syncProjectCwd definition and usages in chat sidebar
description: Grep of sidebar/index.tsx found the callback at line 769 and three call sites
resource: agentmemory://observation/obs_msabr2qe_6046b19515f8
tags: ["React useCallback", "project working directory sync", "desktop chat sidebar", "dependency array", "search"]
timestamp: 2026-08-01T12:05:16.305286+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 2
confidence: 1
---
# Summary

A grep was run to find where syncProjectCwd is defined and used in the desktop chat sidebar component. The results show a useCallback definition plus two usage sites: one syncing the entered project and one syncing a selected project. This confirms the function is wired into project-selection handlers in the sidebar.

## Facts
- syncProjectCwd is defined with useCallback at line 769 in sidebar/index.tsx
- It is called at line 792 inside a handler that passes enteredProject, with syncProjectCwd included in a dependencies array at line 794
- It is called at line 822 with a project argument, and syncProjectCwd appears in a dependencies array at line 827 alongside projectModel

## Concepts
- React useCallback
- project working directory sync
- desktop chat sidebar
- dependency array

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 2 · Confidence: 1_
