---
type: file_edit
title: Update session test mocks
description: Mocking session helpers to test dead-id eviction
resource: agentmemory://observation/obs_mtk3kpwg_7aefe3d1d4c3
tags: ["Vitest mocking", "partial module mocking", "session management", "dead-id eviction", "file_edit"]
timestamp: 2026-09-02T12:53:46.908958+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 5
confidence: 1
---
# Summary

The test file for resolve-stored-session was updated to mock session persistence helpers. This allows testing the dead-id eviction logic without interacting with Electron's localStorage.

## Facts
- Added imports for getRememberedSessionId and setRememberedSessionId from '@/store/session'
- Implemented partial mock of '@/store/session' using vi.mock with importActual
- Created Vitest mock references for the new session helpers

## Concepts
- Vitest mocking
- partial module mocking
- session management
- dead-id eviction

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts`

_Importance: 5 · Confidence: 1_
