---
type: FileRead
title: Read project-filter.ts implementation
description: Reviewing sidebar project filtering logic
resource: agentmemory://observation/obs_muwfwr6m_5441acb45bf6
tags: ["project filtering", "sidebar state management", "fail-open strategy", "session history", "fileread"]
timestamp: 2026-10-06T08:52:00.281862+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 3
confidence: 1
---
# Summary

The file contains two utility functions for managing the sidebar project view. These functions ensure that the sidebar correctly handles stale project IDs and distinguishes between explicit user projects and auto-promoted repositories based on session activity.

## Facts
- resolveLiveProjectFilter filters project IDs against a provided tree to ensure only existing projects are shown, implementing a fail-open strategy.
- filterToSessionBearingProjects filters projects based on auto-promotion status and session counts to maintain session history behavior.
- The filter storage is shared across profiles and must handle stale IDs from deleted or rebuilt projects.

## Concepts
- project filtering
- sidebar state management
- fail-open strategy
- session history

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-filter.ts`

_Importance: 3 · Confidence: 1_
