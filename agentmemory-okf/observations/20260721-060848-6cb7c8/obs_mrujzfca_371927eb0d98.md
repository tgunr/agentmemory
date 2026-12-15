---
type: FileRead
title: Read use-statusbar-items.tsx hook
description: Inspecting status bar item logic and store dependencies
resource: agentmemory://observation/obs_mrujzfca_371927eb0d98
tags: ["React hooks", "nanostores", "status bar implementation", "state management", "fileread"]
timestamp: 2026-07-21T11:11:24.004040+00:00
source: agentmemory
session_id: 20260721_060848_6cb7c8
importance: 3
confidence: 1
---
# Summary

The user is inspecting the implementation of the status bar items hook. This file reveals the various global stores that drive the status bar's real-time information, including session, subagents, and system updates.

## Facts
- The hook `useStatusbarItems` manages various status bar elements using `@nanostores/react`.
- Dependencies include session status ($activeSessionId, $busy, $currentUsage), subagent status ($subagentsBySession), and update status ($updateStatus).
- It utilizes i18n for localized labels via `useI18n`.
- It handles complex UI states like 'terminal takeover', 'gateway restarting', and 'yolo active' mode.

## Concepts
- React hooks
- nanostores
- status bar implementation
- state management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 3 · Confidence: 1_
