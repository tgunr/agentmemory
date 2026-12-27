---
type: CommandRun
title: Listed stream and state store files matching hash patterns
description: Post-tool-call hook output from terminal listing agentmemory data files
resource: agentmemory://observation/obs_mxxycpib_5f6b01042327
tags: ["stream store", "state store", "memory observation files", "agentmemory", "commandrun"]
timestamp: 2026-12-22T00:15:10.883080+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 2
confidence: 1
---
# Summary

A terminal command listed files in the agentmemory stream_store and state_store.db directories, filtering for filenames containing "3fb2" or "8db7". The output revealed three binary stream files and three matching observation files, all with timestamps from mid-to-late October 2025. This indicates memory stream data exists for the searched hash patterns.

## Facts
- Command searched ~/data/agentmemory/data/stream_store and ~/data/agentmemory/data/state_store.db for filenames containing "3fb2" or "8db7"
- Found three .bin files in stream_store matching the pattern: evt_14bb53fb2001vTqFUE1jVHGCcH.bin (340 bytes), evt_17f253fb2001kRvv8WITD0MAeU.bin (516 bytes), local-b1839deff6fa5dcf260278625912bc400f15df4f2cca8aadf3fb2311113100d0.bin (10176 bytes)
- Found corresponding mem:obs files: evt_14bb53fb2001vTqFUE1jVHGCcH.bin, evt_17f253fb2001kRvv8WITD0MAeU.bin, local-b1839deff6fa5dcf260278625912bc400f15df4f2cca8aadf3fb2311113100d0.bin
- Command completed successfully with exit code 0 and no error message

## Concepts
- stream store
- state store
- memory observation files
- agentmemory

## Files
- `~/data/agentmemory/data/stream_store/stream%3Amem-live%3Aevt_14bb53fb2001vTqFUE1jVHGCcH.bin`
- `~/data/agentmemory/data/stream_store/stream%3Amem-live%3Aevt_17f253fb2001kRvv8WITD0MAeU.bin`
- `~/data/agentmemory/data/stream_store/stream%3Amem-live%3Alocal-b1839deff6fa5dcf260278625912bc400f15df4f2cca8aadf3fb2311113100d0.bin`
- `~/data/agentmemory/data/state_store.db`

_Importance: 2 · Confidence: 1_
