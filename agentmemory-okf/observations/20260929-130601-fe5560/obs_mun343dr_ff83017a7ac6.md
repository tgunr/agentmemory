---
type: FileRead
title: Read submit.ts slice (prompt submission logic)
description: apps/desktop/src/app/session/hooks/use-prompt-actions/submit.ts offset 10000-24000
resource: agentmemory://observation/obs_mun343dr_ff83017a7ac6
tags: ["queue drain session binding", "cross-session leak prevention", "prompt submission", "fileread"]
timestamp: 2026-09-29T19:43:52.091242+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

Read a middle slice of submit.ts covering prompt submission target resolution. The code guards against read-only transcript sends, cross-session leaks from background queue drains, and stale queued runtime ids by verifying against the central binding before proceeding. The read was truncated partway through pinning the foreground session context.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/submit.ts
- targetStoredSessionId resolves from options.storedSessionId or selectedStoredSessionIdRef, with read-only transcript sends blocked (#94724)
- isBackgroundQueueDrain is true only when fromQueue and storedSessionId differ from selectedStoredSessionIdRef
- sessionId derived from options.sessionId or activeSessionIdRef unless background drain (then null)
- For fromQueue drains with differing sessionId/storedSessionId, stale queued runtime id is dropped if getRuntimeIdForStoredSession mismatch
- startingActiveSessionId pinned for the async submit pipeline to prevent cross-session redirect (#54527)
- Output truncated mid-statement at "const select"

## Concepts
- queue drain session binding
- cross-session leak prevention
- prompt submission

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/submit.ts`

_Importance: 3 · Confidence: 1_
