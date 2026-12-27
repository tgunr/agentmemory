---
type: CommandRun
title: Failed to read binary memory store as JSON
description: Attempted to inspect agentmemory state store directly
resource: agentmemory://observation/obs_mxxygjl0_463286d956f9
tags: ["binary file parsing", "agentmemory state store", "commandrun"]
timestamp: 2026-12-22T00:18:09.828768+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

A Python script attempted to load the agentmemory state store file as JSON but failed because the file is binary. The file is ~35MB and contains non-UTF-8 bytes. Need to use appropriate binary/SQLite parsing instead.

## Facts
- File attempted: /Users/davec/data/agentmemory/data/state_store.db/mem%3Amemories.bin
- Error: 'utf-8' codec can't decode byte 0xa6 in position 35033320: invalid start byte
- The file is binary, not plain JSON text
- Intended to find entries related to keys containing 'ehotd0', 'xvmwcbr', or 'xvmwst7'

## Concepts
- binary file parsing
- agentmemory state store

## Files
- `/Users/davec/data/agentmemory/data/state_store.db/mem%3Amemories.bin`

_Importance: 3 · Confidence: 1_
