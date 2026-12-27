---
type: discovery
title: LevelDB SSTable block scanner found zero blocks across 5 .ldb files
description: Restart-array + CRC heuristic failed on all sampled SSTables
resource: agentmemory://observation/obs_mtyemvjo_94236bde0682
tags: ["LevelDB SSTable format", "block parsing", "CRC32 validation", "restart array", "discovery"]
timestamp: 2026-09-12T13:12:09.777648+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A heuristic block scanner attempted to locate LevelDB data blocks by anchoring on the restart array and validating the trailing type+CRC. It found no valid blocks in any of the five sampled .ldb files, indicating the heuristic's assumptions (restart offset ranges, CRC layout, or block size bounds) are wrong. Footer handle decoding was also ambiguous, leaving SSTable structure unresolved.

## Facts
- Scanned files: 012640.ldb, 012641.ldb, 018929.ldb, 018931.ldb, 018933.ldb
- Heuristic: scan every position as uint32 num_restarts, validate restart offsets increasing and CRC32 over block data + type byte
- Result: 0 blocks found in every file
- Footer parsing also inconclusive: metaindex handle (offset=0, size=0) suggests empty metaindex; index handle varint interpretation ambiguous
- Files are ~501KB (018929.ldb), so real data blocks exist

## Concepts
- LevelDB SSTable format
- block parsing
- CRC32 validation
- restart array

## Files
- `012640.ldb`
- `012641.ldb`
- `018929.ldb`
- `018931.ldb`
- `018933.ldb`

_Importance: 5 · Confidence: 1_
