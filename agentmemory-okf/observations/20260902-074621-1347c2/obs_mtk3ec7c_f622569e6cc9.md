---
type: FileRead
title: Read session actions utils for message projection
description: Lines 883-981 of use-session-actions/utils.ts
resource: agentmemory://observation/obs_mtk3ec7c_f622569e6cc9
tags: ["TypeScript message projection", "session hooks", "inflight assistant corrections", "transcript dedupe", "fileread"]
timestamp: 2026-09-02T12:48:49.218796+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 2
confidence: 1
---
# Summary

Read a section of use-session-actions/utils.ts showing how the assistant inflight dump is projected into the message stream, handling correction offsets, tail streaming, fallback single-segment projection, and queued user messages. The file also contains transcript matching helpers and documentation for deduplicating inflight user messages against the persisted transcript.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts
- Lines 886-916 project inflight assistant dump with correction offsets when projectAssistantDump, correctionOffsetsUsable, no inflightError, and inflightAssistant are all true
- Segments are pushed with ids like inflight-assistant-segment-{index}-{sessionId}, corrections pushed via pushCorrection, then a tail segment with liveStreamId
- Fallback branch (lines 917-932) pushes inflightAssistant as a single segment then all inflightCorrections when projection conditions are not met
- Queued user messages are appended as user-queued-{sessionId} if queuedUser exists (lines 934-940)
- Helper functions normalizedMessageText and transcriptAnchorMatches defined at lines 945-962
- Comment block for dedupeInflightUserAgainstTranscript explains safe dedupe of inflight.user against persisted transcript without global text dedupe

## Concepts
- TypeScript message projection
- session hooks
- inflight assistant corrections
- transcript dedupe

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`

_Importance: 2 · Confidence: 1_
