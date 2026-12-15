---
type: CommandRun
title: Search for projectOverview in sidebar component
description: grep execution on app/chat/sidebar/index.tsx
resource: agentmemory://observation/obs_mwvbdm5l_88123efdc3bb
tags: ["React props", "conditional logic", "component state management", "commandrun"]
timestamp: 2026-11-24T23:16:47.337009+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 3
confidence: 1
---
# Summary

The agent searched for usage of the "projectOverview" variable within the sidebar component. This reveals how project overview data is computed, null-checked, and passed down to child components.

## Facts
- grep found 8 occurrences of "projectOverview" in app/chat/sidebar/index.tsx
- projectOverview is derived from agentProjectTree if projectsActive is true and !inProject
- projectOverview is passed as a prop to a component (lines 1982-1984)

## Concepts
- React props
- conditional logic
- component state management

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 3 · Confidence: 1_
