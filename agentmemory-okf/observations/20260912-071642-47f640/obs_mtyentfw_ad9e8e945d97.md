---
type: discovery
title: Snappy decompress attempts after sessionTiles key all failed
description: Key "hermes.desktop.sessionTiles.v2" sits in an uncompressed LevelDB restart array, not followed by its value
resource: agentmemory://observation/obs_mtyentfw_ad9e8e945d97
tags: ["LevelDB block format", "LevelDB restart array", "Snappy compression", "Hermes LevelDB snapshot", "discovery"]
timestamp: 2026-09-12T13:12:53.701497+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

The experiment confirmed that naively decompressing bytes after the restart-array key does not yield the value. The next bytes are LevelDB restart metadata, so the correct approach is to locate block boundaries via restart arrays and decompress each block's snappy payload before parsing entries. This is intermediate debugging toward extracting the 'lastSessionId' value.

## Facts
- File /tmp/hermes-ls-snapshot/018929.ldb; key located at byte offset region 72692-72722
- Bytes immediately after key_end (72722): 01 da b5 00 00 00 00 00
- snappy.decompress tried from offsets key_end..key_end+7 with lengths 200/400/800/1500/3000; none succeeded
- Because the key is stored in a restart array, trailing bytes are restart offsets/counts, not the compressed value
- Value {"develop":[...]} is elsewhere in the same block and requires proper block boundary parsing

## Concepts
- LevelDB block format
- LevelDB restart array
- Snappy compression
- Hermes LevelDB snapshot

## Files
- `/tmp/hermes-ls-snapshot/018929.ldb`

_Importance: 4 · Confidence: 1_
