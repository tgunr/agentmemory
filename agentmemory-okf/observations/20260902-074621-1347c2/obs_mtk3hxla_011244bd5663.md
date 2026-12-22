---
type: FileRead
title: Read session actions utils.ts imports section
description: Lines 14-43 of 1832, truncated at offset 44
resource: agentmemory://observation/obs_mtk3hxla_011244bd5663
tags: ["session state management", "Zustand store imports", "session hooks", "fileread"]
timestamp: 2026-09-02T12:51:36.906846+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 4
confidence: 1
---
# Summary

Read the imports and re-export section of utils.ts in the session-actions hooks module. The file imports session state variables, getters, and setters from @/store/session along with a type from session-request-router, then re-exports sessionMatchesStoredId. This is a central utility file shared across many session-actions/tile call sites.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts
- File size: 68186 bytes, total lines: 1832, read is truncated
- Imports from '@/store/session': $cronSessions, $currentCwd, $messagingSessions, $sessions, commitWorkspaceCwdForSelectedSession, getRememberedSessionId, releaseWorkspaceCwdOwner, rememberedSessionProfile, sessionMatchesStoredId, setCronSessions, setCurrentBranch, setCurrentCwdTransient, setCurrentFastMode, setCurrentModel, setCurrentPersonality, setCurrentProvider, setCurrentReasoningEffort, setCurrentServiceTier, setCurrentUsage, setMessagingSessions, setSessionOwnerHint, setSessions, setWorkspaceCwdOwner, setYoloActive
- Imports type SessionProfileRoute from '@/store/session-request-router'
- Re-exports sessionMatchesStoredId as canonical definition lives in @/store/session

## Concepts
- session state management
- Zustand store imports
- session hooks

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`

_Importance: 4 · Confidence: 1_
