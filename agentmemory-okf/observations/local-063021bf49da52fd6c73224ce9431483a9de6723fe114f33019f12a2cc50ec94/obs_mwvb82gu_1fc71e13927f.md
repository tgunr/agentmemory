---
type: Search
title: Search project tree management logic
description: Searching for project tree state updates and refresh functions
resource: agentmemory://observation/obs_mwvb82gu_1fc71e13927f
tags: ["state management", "project tree synchronization", "reactive stores", "search"]
timestamp: 2026-11-24T23:12:28.542766+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 5
confidence: 1
---
# Summary

The search identified how the project tree state is managed and updated within the desktop application's store. This reveals the core logic for project tree synchronization and manual refresh triggers.

## Facts
- Found 20 matches in projects.ts related to $projectTree.set, fetchProjectTree, and refreshProjectTree
- The $projectTree store is updated using .set() in multiple locations (lines 502, 726, 1108, 1216, 1255, 1351, 1391)
- Multiple refresh functions exist: refreshProjectTree, refreshProjectTreeOn, and refreshProjectTreeAcrossProfiles

## Concepts
- state management
- project tree synchronization
- reactive stores

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 5 · Confidence: 1_
