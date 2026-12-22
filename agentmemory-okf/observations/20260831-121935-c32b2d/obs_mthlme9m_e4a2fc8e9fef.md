---
type: CommandRun
title: Grok export import manifest written with 121 conversations
description: SHA256-verified ZIP recorded in import-manifest.json
resource: agentmemory://observation/obs_mthlme9m_e4a2fc8e9fef
tags: ["data import manifest", "conversation deduplication", "Grok export", "OKF bundle", "SHA256 verification", "commandrun"]
timestamp: 2026-08-31T18:55:39.702062+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 5
confidence: 1
---
# Summary

A Python script processed a Grok export JSON and ZIP file, computing a SHA256 hash and writing an import manifest tracking 121 conversation IDs created between 2025-02-25 and 2026-08-31. The manifest prevents duplicate imports by recording all already-imported conversation IDs, since Grok only offers full-history exports without date-range filtering.

## Facts
- 121 conversation IDs recorded in manifest at /Users/davec/data/consolidated-okf/import-manifest.json
- Conversation created range: 2025-02-25 to 2026-08-31
- Max conversation modify time: 2026-08-31T15:36:47.611607Z
- ZIP SHA256 computed for /Users/davec/Downloads/0b23b38b-0db2-4f8b-b17d-2b9a640d6cc2.zip
- Manifest notes Grok exports FULL history only (no date-range option); adapter skips already-imported IDs
- Import performed by grok_to_okf.py + okf_to_agentmemory.py
- Command exit code: 0

## Concepts
- data import manifest
- conversation deduplication
- Grok export
- OKF bundle
- SHA256 verification

## Files
- `/tmp/grok-export-inspect/prod-grok-backend.json`
- `/Users/davec/Downloads/0b23b38b-0db2-4f8b-b17d-2b9a640d6cc2.zip`
- `/Users/davec/data/consolidated-okf/import-manifest.json`

_Importance: 5 · Confidence: 1_
