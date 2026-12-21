---
type: FileRead
title: Session resume transcript recovery logic
description: Reading use-session-actions/index.ts lines 980-1039
resource: agentmemory://observation/obs_msbx3zg5_e6e2a5089cc6
tags: ["session resume", "in-flight turn recovery", "transcript fallback", "stream ID reconciliation", "requestAnimationFrame view sync", "TypeScript", "fileread"]
timestamp: 2026-08-02T14:50:56.689207+00:00
source: agentmemory
session_id: 20260802_074724_a39284
importance: 5
confidence: 1
---
# Summary

The read covers session resume state reconciliation in a desktop app hook, including runtime updates and stream recovery. It shows a REST transcript fallback when gateway resume fails and emphasizes a nested try/catch to prevent a permanently stuck thread loader. This is important for understanding resume reliability and transcript consistency.

## Facts
- Read lines 980-1039 of /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/index.ts; file has 1469 total lines, 61639 bytes, and was truncated with next offset 1040.
- Resume reconciliation calls patchSessionWorkspace(storedSessionId, runtimeInfo?.cwd), then updateSessionState with resumed.session_id, runtimeInfo, messagesForView, busy: resumedRunning, awaitingResponse: resumedRunning and not recoveredInFlightTail, and inFlightRecovery fields when applied, including sawAssistantPayload, streamId, and turnStartedAt.
- The code comments that updateSessionState stages view sync through requestAnimationFrame, so it conditionally calls setMessages(messagesForView) when chatMessageArraysEquivalent($messages.get(), messagesForView) is false to commit one reconciled transcript build instead of an eager prefetch build plus a later runtime projection build.
- If the gateway resume RPC fails, the code falls back to getSessionMessages(storedSessionId, sessionProfile) to show history; this fallback is wrapped in its own try/catch because an unguarded throw would skip setMessages and leave activeSessionId null with an empty transcript.
- The comments identify that state as messagesEmpty and not activeSessionId, which the thread loader latches onto forever with no recovery path, causing the open-in-new-window stuck-loading bug even after a nap.
- On the failed-resume fallback, if resumedSameSelectedSession is true it calls preserveLocalPendingTurnMessages($messages.get(), resumeStartMessages) to keep local pending turn messages; the comment says the journal is the only carrier of a crashed turn's progress when there is no live projection.

## Concepts
- session resume
- in-flight turn recovery
- transcript fallback
- stream ID reconciliation
- requestAnimationFrame view sync
- TypeScript

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/index.ts`

_Importance: 5 · Confidence: 1_
