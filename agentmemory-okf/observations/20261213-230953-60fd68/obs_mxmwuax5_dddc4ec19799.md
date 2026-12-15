---
type: CommandRun
title: Search for readKey function usage
description: Grep for readKey implementation in desktop application
resource: agentmemory://observation/obs_mxmwuax5_dddc4ec19799
tags: ["localStorage", "data persistence", "error handling", "TypeScript", "commandrun"]
timestamp: 2026-12-14T06:47:24.617091+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

The agent searched for the implementation of the 'readKey' function to understand how storage access is handled in the desktop app. It identified the function in storage.ts, which wraps localStorage with error handling and persistence event emission.

## Facts
- readKey is exported from apps/desktop/src/lib/storage.ts
- The function uses window.localStorage.getItem(key) to retrieve values
- It includes error handling for restricted contexts (e.g., private mode) and returns null if unavailable
- The function triggers an emitPersistence call after the read operation

## Concepts
- localStorage
- data persistence
- error handling
- TypeScript

## Files
- `apps/desktop/src/lib/storage.ts`

_Importance: 4 · Confidence: 1_
