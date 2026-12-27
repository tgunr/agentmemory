---
type: CommandRun
title: Inspected macOS voicedb SQLite schema
description: Terminal command queried ~/Library/Accessibility/voicedb.sqlite tables and schema
resource: agentmemory://observation/obs_mwzetd0b_496ec490723b
tags: ["SQLite database schema inspection", "macOS Accessibility voicedb", "voice metadata table", "commandrun"]
timestamp: 2026-11-27T20:04:05.531089+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 4
confidence: 1
---
# Summary

An agent ran sqlite3 against the macOS Accessibility voicedb database to list tables and dump the schema. The result confirms a voices table storing voice metadata with indexes for lookup by group key, traits, voice ID, alternate IDs, and languages. This discovery establishes the structure of locally available voice assets for potential integration or querying.

## Facts
- Database contains a single table named "voices"
- voices table columns include id, voiceId, voiceIdLower, loaderId, name, quality, alternateIds, gender, type, downloadSizeBytes, diskSizeBytes, assetId, componentSubtype, componentManufacturer, primaryLocales, secondaryLocales, languages, newerAssetId, state, traits, loaderPriority, groupKey, supersedingVoiceIdentifier
- Indexes exist on groupKey, traits, voiceIdLower (NOCASE), alternateIds (NOCASE), and languages (NOCASE)
- Command completed successfully with exit code 0 in 731 ms

## Concepts
- SQLite database schema inspection
- macOS Accessibility voicedb
- voice metadata table

## Files
- `~/Library/Accessibility/voicedb.sqlite`

_Importance: 4 · Confidence: 1_
