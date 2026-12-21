---
type: FileRead
title: Read fix_cp857_names.py lines 20-54
description: CP1254/CP857 filename repair script, truncated at 35 of 89 lines
resource: agentmemory://observation/obs_mw8dyr2e_6d5851e9219d
tags: ["CP1254/CP857 encoding conversion", "filename corruption repair", "bottom-up directory traversal", "code page 857 (CP857)", "fileread"]
timestamp: 2026-11-08T22:10:30.660475+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 5
confidence: 1
---
# Summary

Read a portion of fix_cp857_names.py, a Python repair script that fixes filename encoding corruption by round-tripping strings through CP1254 bytes and decoding as CP857. The code handles undefined CP1254 control bytes by preserving their raw values, validates corruption markers, and walks the filesystem bottom-up so nested items are renamed before enclosing directories.

## Facts
- File path: /Users/davec/.hermes/cache/scratch/fix_cp857_names.py
- Total file size: 89 lines, 3283 bytes; read showed lines 20-54
- cp1254_bytes() encodes characters via cp1254, preserving undefined control bytes 0x80-0x9F for CP857 recovery
- convert(name) rejects names with U+FFFD replacement character, then encodes cp1254 and decodes cp857
- convert requires at least one CP1254/CP857 corruption marker (SIGNALS or byte range 0x80-0x9F)
- Main loop uses os.walk(root, topdown=False) for bottom-up processing of files and directories

## Concepts
- CP1254/CP857 encoding conversion
- filename corruption repair
- bottom-up directory traversal
- code page 857 (CP857)

## Files
- `/Users/davec/.hermes/cache/scratch/fix_cp857_names.py`

_Importance: 5 · Confidence: 1_
