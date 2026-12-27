---
type: FileRead
title: Read observe.ts observation registration module
description: Memory compression engine's core observation ingestion function
resource: agentmemory://observation/obs_mrto1vhy_da15841ab878
tags: ["observation ingestion", "deduplication", "privacy sanitization", "image extraction", "fileread"]
timestamp: 2026-07-20T20:17:30.543357+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 6
confidence: 1
---
# Summary

Read the observation ingestion module that registers the mem::observe function. It validates payloads, deduplicates via hashing, sanitizes private data, extracts images, and constructs RawObservation records. Content was truncated mid-function during image extraction logic.

## Facts
- File path: /Volumes/AI/agentmemory/src/functions/observe.ts
- Exports extractImage(d): recursively extracts image data from strings (data:image/, iVBORw0KGgo, /9j/ prefixes) or objects (image_data, image_path, imageBase64, imagePath keys)
- Exports registerObserveFunction(sdk, kv, dedupMap?, maxObservationsPerSession?): registers "mem::observe" function
- Validates payload requires sessionId (string), hookType (string), timestamp (string)
- Generates observation id via generateId("obs")
- Dedup: computes hash from sessionId + tool_name (or hookType) + tool_input; returns deduplicated if duplicate
- Sanitizes payload.data via stripPrivateData (JSON round-trip, fallback to string)
- Builds RawObservation with id, sessionId, timestamp, hookType, raw fields
- Imports: iii-sdk, types, state/schema, state/kv, privacy, dedup, keyed-mutex, config, compress-synthetic, search, logger, image-store

## Concepts
- observation ingestion
- deduplication
- privacy sanitization
- image extraction

## Files
- `/Volumes/AI/agentmemory/src/functions/observe.ts`

_Importance: 6 · Confidence: 1_
