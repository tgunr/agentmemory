---
type: CommandRun
title: Copy abacus export JSON files to consolidated directory
description: 459 files totaling 11M copied to raw/abacus
resource: agentmemory://observation/obs_mti8wqpl_a6dd4a1a2f3b
tags: ["data consolidation", "file copy", "abacus export", "commandrun"]
timestamp: 2026-09-01T05:47:33.558484+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 4
confidence: 1
---
# Summary

Copied abacus export JSON files from /tmp/abacus-export into the consolidated OKF data directory under raw/abacus. The operation completed successfully with 459 files totaling 11M.

## Facts
- Created directory ~/data/consolidated-okf/raw/abacus
- Copied all .json files from /tmp/abacus-export/full/ into destination
- Copied .json files from /tmp/abacus-export/ root into destination (errors suppressed)
- 459 files present in destination after copy
- Total size of destination directory is 11M

## Concepts
- data consolidation
- file copy
- abacus export

## Files
- `~/data/consolidated-okf/raw/abacus`

_Importance: 4 · Confidence: 1_
