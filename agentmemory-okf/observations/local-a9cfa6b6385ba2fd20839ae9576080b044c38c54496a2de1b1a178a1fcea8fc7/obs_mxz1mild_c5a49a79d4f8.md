---
type: CommandRun
title: Music library artist/tag mismatch analysis
description: Python script compared library artist field vs ID3 tag_artist field across singles
resource: agentmemory://observation/obs_mxz1mild_c5a49a79d4f8
tags: ["music metadata tag mismatch", "artist name normalization", "ID3 tag_artist vs library artist reconciliation", "metadatos de música, discrepancia artista", "commandrun"]
timestamp: 2026-12-22T18:34:33.505130+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A Python script was run to audit music library metadata by comparing the library's artist field against ID3 tag_artist values. It found 463 discrepancies, of which 48 are merely formatting/word-order differences and 415 are genuine artist mismatches, suggesting widespread tagging errors or misattributed tracks in the library.

## Facts
- Tool: execute_code, duration 6570 ms, status ok
- Data source: /tmp/singles_with_tags.json
- 463 records have nonempty tag_artist differing from library artist
- 48 are same-name differences only (word order/punctuation, e.g. 'Adams, Bryan' vs 'Bryan Adams')
- 415 are real artist name mismatches
- Top mismatch: ('Three Dog Night', 'Kygo') x5; ('Three Dog Night', 'Badfinger') x4; ('Three Dog Night', 'Various Artists') x4
- Normalization used: NFKD unicode, lowercase, strip non-alphanumeric, token-set comparison
- Unique artist_id count printed at end (truncated output)

## Concepts
- music metadata tag mismatch
- artist name normalization
- ID3 tag_artist vs library artist reconciliation
- metadatos de música, discrepancia artista

## Files
- `/tmp/singles_with_tags.json`

_Importance: 4 · Confidence: 1_
