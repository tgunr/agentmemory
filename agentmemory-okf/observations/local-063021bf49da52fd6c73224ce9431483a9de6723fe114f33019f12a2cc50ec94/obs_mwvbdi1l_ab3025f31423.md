---
type: CommandRun
title: Search for agentProjectTree usage
description: Grep command to locate project tree logic in sidebar component
resource: agentmemory://observation/obs_mwvbdi1l_ab3025f31423
tags: ["React component state", "tree structure", "state persistence", "commandrun"]
timestamp: 2026-11-24T23:16:42.009105+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 4
confidence: 1
---
# Summary

The agent executed a grep command to find where agentProjectTree is defined and used within the chat sidebar. This reveals the logic governing how project trees are stored and displayed in the UI.

## Facts
- Found multiple usages of agentProjectTree in app/chat/sidebar/index.tsx
- agentProjectTree is derived from projectModel when worktreeGroupingActive is true
- agentProjectTree persists even after leaving a Project
- The variable is used to determine projectsActive and projectOverview

## Concepts
- React component state
- tree structure
- state persistence

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 4 · Confidence: 1_
