---
type: CommandRun
title: Analyzed single-track album directory distribution
description: Python script counted audio files per folder from /tmp/single_track_albums_files.tsv
resource: agentmemory://observation/obs_mxz0hjem_183f615c5c10
tags: ["file system directory scanning", "audio file extension filtering", "TSV data classification", "collections.Counter aggregation", "commandrun"]
timestamp: 2026-12-22T18:02:41.662512+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

Executed Python code to classify rows from /tmp/single_track_albums_files.tsv by counting audio files in each track's directory. The analysis found 1326 genuinely single-file folders out of 1347 total rows, with only 21 rows belonging to multi-file folders and no missing directories. This confirms the vast majority of entries are single-track albums contained in folders with exactly one audio file.

## Facts
- Total classified rows: 1347
- Genuinely single-file folders (1 audio file): 1326
- Multi-file folders (incomplete matches, n>1): 21
- Missing directories (OSError): 0
- Audio extensions checked: .mp3, .m4a, .m4b, .flac, .wav, .aac, .ogg, .wma, .alac, .aiff, .m4p
- Directory count distribution: 1:1326, 2:6, 3:3, 6:1, 7:1, 8:1, 10:1, 11:1, 12:1, 13:1, 15:4, 27:1
- Script cached directory counts to avoid repeated os.listdir calls

## Concepts
- file system directory scanning
- audio file extension filtering
- TSV data classification
- collections.Counter aggregation

## Files
- `/tmp/single_track_albums_files.tsv`

_Importance: 5 · Confidence: 1_
