---
type: Search
title: Located i18n translation keys for project move messages
description: Grep in desktop i18n type definitions found project move message keys
resource: agentmemory://observation/obs_mvuhavgg_2245eff10ae0
tags: ["i18n", "TypeScript type definitions", "translation keys", "project move messages", "search"]
timestamp: 2026-10-30T04:35:08.605426+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 2
confidence: 1
---
# Summary

A grep in the desktop internationalization type file identified three project move-related translation keys. These definitions indicate messages for moving projects, failed moves, and no projects being available.

## Facts
- Command searched /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types_projects.ts for moveNoProjects, movedTo, and moveFailed.
- Line 32 defines movedTo: (name: string) => string.
- Line 33 defines moveFailed: string.
- Line 36 defines moveNoProjects: string.

## Concepts
- i18n
- TypeScript type definitions
- translation keys
- project move messages

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types_projects.ts`

_Importance: 2 · Confidence: 1_
