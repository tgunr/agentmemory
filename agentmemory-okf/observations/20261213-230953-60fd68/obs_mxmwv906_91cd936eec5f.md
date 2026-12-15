---
type: CommandRun
title: Terminal command failed with Illegal byte sequence
description: Attempting to grep bot metadata from LevelDB storage
resource: agentmemory://observation/obs_mxmwv906_91cd936eec5f
tags: ["LevelDB", "grep regex", "encoding errors", "Illegal byte sequence", "commandrun"]
timestamp: 2026-12-14T06:48:08.790444+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

An attempt to extract bot metadata from a LevelDB .ldb file using grep and cut failed. The 'cut' command encountered non-standard byte sequences in the piped input, causing the process to exit with an error.

## Facts
- Command: cd ~/Library/Application\ Support/Hermes/Local\ Storage/leveldb && LC_ALL=C grep -a -o -E '.{0,80}-bots\.bot-meta-v2.{0,120}' 000691.ldb | head -3 | cut -c1-260
- Error: cut: stdin: Illegal byte sequence
- Exit code: 1

## Concepts
- LevelDB
- grep regex
- encoding errors
- Illegal byte sequence

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/000691.ldb`

_Importance: 4 · Confidence: 1_
