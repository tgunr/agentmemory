---
type: FileRead
title: Read lesson memory save and recall functions
description: Implementation in src/functions/lessons.ts shows lesson persistence and reinforcement behavior.
resource: agentmemory://observation/obs_mrto1hbc_c3bb194f48ff
tags: ["lesson memory store", "KV StateKV persistence", "ID fingerprinting deduplication", "confidence reinforcement", "audit logging", "keyword recall scoring", "fileread"]
timestamp: 2026-07-20T20:17:12.164254+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 2
confidence: 1
---
# Summary

The read shows how lessons are deduplicated by content fingerprint, reinforced on repeats, and recalled with basic keyword scoring. This is useful for understanding the agent memory lesson persistence and retrieval behavior.

## Facts
- Read /Volumes/AI/agentmemory/src/functions/lessons.ts; output was truncated during the mem::lesson-recall scoring implementation.
- The file defines reinforceLesson, which increments reinforcements, raises confidence toward 1.0 by 0.1 times the remaining confidence gap, and updates lastReinforcedAt and updatedAt.
- registerLessonsFunctions registers mem::lesson-save and mem::lesson-recall using the iii-sdk sdk and a StateKV kv store.
- mem::lesson-save rejects empty trimmed content, computes fingerprintId with namespace lsn from lowercased trimmed content, and checks KV.lessons for an existing non-deleted lesson.
- For an existing lesson it reinforces it, fills context when missing, saves it, records a lesson_strengthen audit with failures swallowed, and returns success with action strengthened.
- For a new lesson it defaults confidence to 0.5 when the supplied value is not a number from 0 to 1 inclusive, sets source to manual by default, sourceIds to an empty array, tags to an empty array, decayRate to 0.05, and records a lesson_save audit.
- mem::lesson-recall rejects empty trimmed query, defaults minConfidence to 0.1 and limit to 10, lists KV.lessons, filters out deleted lessons and those below the confidence threshold, optionally filters by project, and scores content, context, and tags against query terms longer than one character.

## Concepts
- lesson memory store
- KV StateKV persistence
- ID fingerprinting deduplication
- confidence reinforcement
- audit logging
- keyword recall scoring

## Files
- `/Volumes/AI/agentmemory/src/functions/lessons.ts`

_Importance: 2 · Confidence: 1_
