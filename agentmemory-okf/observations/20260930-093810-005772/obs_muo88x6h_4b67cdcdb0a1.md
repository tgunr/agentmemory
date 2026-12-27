---
type: Search
title: Found ALL_PROJECTS sentinel in project-scope store
description: Search for export const ALL_PROJECTS in desktop project scope module
resource: agentmemory://observation/obs_muo88x6h_4b67cdcdb0a1
tags: ["project scope", "sentinel constant", "desktop store", "synchronous reset", "persistence key", "search"]
timestamp: 2026-09-30T14:55:21.590936+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 2
confidence: 1
---
# Summary

A search for the ALL_PROJECTS symbol located a sentinel constant used as a special project scope value in the desktop project scope store. The module is designed to be dependency-light so stores can reset it synchronously before a fresh draft resolves its working directory. A nearby key suggests project scope persistence.

## Facts
- Search for export const ALL_PROJECTS returned matches in /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-scope.ts, with total_count 5.
- Line 15 exports const ALL_PROJECTS = '__all_projects__'.
- Lines 13-14 explain this is a dependency-light module so stores can reset it synchronously before a fresh draft resolves its cwd from it.
- Line 17 defines PROJECT_SCOPE_KEY = 'hermes.desktop.projectScope'.

## Concepts
- project scope
- sentinel constant
- desktop store
- synchronous reset
- persistence key

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-scope.ts`

_Importance: 2 · Confidence: 1_
