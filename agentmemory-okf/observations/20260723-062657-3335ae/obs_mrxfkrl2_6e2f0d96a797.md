---
type: FileRead
title: Read use-session-state-cache.ts
description: Examining session state caching and synchronization logic
resource: agentmemory://observation/obs_mrxfkrl2_6e2f0d96a797
tags: ["React hooks", "Nanostores", "State synchronization", "Session management", "Reference equality", "fileread"]
timestamp: 2026-07-23T11:31:20.096396+00:00
source: agentmemory
session_id: 20260723_062657_3335ae
importance: 5
confidence: 1
---
# Summary

The file defines a React hook responsible for caching and synchronizing session state between the runtime and the UI. It manages metadata like model selection, service tier, and message lists while optimizing for performance via reference equality checks.

## Facts
- The hook `useSessionStateCache` synchronizes runtime session metadata (model, provider, reasoning effort, etc.) with Nanostores.
- It uses `useRef` to maintain mappings between runtime session IDs and stored session IDs.
- Includes a `sameMessageList` utility for shallow identity checks to prevent unnecessary `$messages` churn.
- Uses `syncRuntimeMetadataToView` to update global session stores from a `ClientSessionState` object.

## Concepts
- React hooks
- Nanostores
- State synchronization
- Session management
- Reference equality

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-state-cache.ts`

_Importance: 5 · Confidence: 1_
