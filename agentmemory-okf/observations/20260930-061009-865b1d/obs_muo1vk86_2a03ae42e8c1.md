---
type: Search
title: Search for connection state patterns in Hermes desktop app
description: Repository scan in ~/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_muo1vk86_2a03ae42e8c1
tags: ["TypeScript", "connection state", "store test", "search"]
timestamp: 2026-09-30T11:57:00.573696+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 2
confidence: 1
---
# Summary

A codebase search was run to locate connection initialization and a ConnectionState type for the desktop app. The results surfaced only a store test file and no shared type definition, so the actual connection state handling remains unidentified from this observation.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop and exited with code 0.
- The only returned hits were in src/store/active-work.test.ts, covering desktopWindow, setActiveWork, and a busy helper around lines 8-11.
- No definition of ConnectionState was found under ../../packages/shared/src or its gateway directories in the results.

## Concepts
- TypeScript
- connection state
- store test

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/active-work.test.ts`

_Importance: 2 · Confidence: 1_
