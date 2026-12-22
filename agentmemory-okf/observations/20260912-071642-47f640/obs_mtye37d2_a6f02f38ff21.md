---
type: CommandRun
title: Inspected transcript-tail store for REST backfill offsets
description: Read-only grep and head of desktop transcript-tail.ts
resource: agentmemory://observation/obs_mtye37d2_a6f02f38ff21
tags: ["REST transcript tail hydration", "transcript backfill", "nanostores atom", "session transcript pagination", "offset pagination", "profile scoping", "commandrun"]
timestamp: 2026-09-12T12:56:51.967368+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

A terminal read-only inspection found the desktop app transcript-tail store implementing REST tail-hydration bookkeeping for sessions. It records whether the newest page was full and the next older offset so the transcript window can backfill over REST after the in-memory store is materialized. The file also defines profile scoping and a 256-row tail limit used by the logic.

## Facts
- grep found export function transcriptTailState at line 153 in store/transcript-tail.ts.
- The file implements REST tail-hydration bookkeeping keyed by stored session id.
- It documents that getLatestSessionMessages loads a small newest-first page instead of a fixed 500-row transcript; when the returned page equals the limit, older rows likely exist on the backend.
- The store records that truncation fact plus the offset for the next older page so the transcript window Show earlier action can backfill over REST once the in-memory store is fully materialized, referenced by app/chat/transcript-backfill.
- Offsets use backend order latest semantics, measured back from the newest row with pages returned chronologically; the page immediately older than N already-loaded tail rows starts at offset N.
- TranscriptTailState includes nextOffset, possiblyTruncated, and optional profile; TranscriptProfileScope accepts null, a string, or an object with optional connectionId and profile fields.
- Exports $transcriptTailBySessionId as a nanostores atom mapping stored session keys to TranscriptTailState; TRANSCRIPT_TAIL_LIMIT is 256 and transcriptTailOrder is a module-level string array.
- TailPage picks messages and pagination from SessionMessagesResponse, and helpers normalize profile scope, build keys, and match entries by stored session id including JSON array keys.

## Concepts
- REST transcript tail hydration
- transcript backfill
- nanostores atom
- session transcript pagination
- offset pagination
- profile scoping

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/transcript-tail.ts`

_Importance: 4 · Confidence: 1_
