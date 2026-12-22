---
type: CommandRun
title: SMB mount and file read performance comparison
description: Benchmarking /Volumes/ai/ollama/.ollama/models vs /tmp/aitest over smbfs
resource: agentmemory://observation/obs_mwa6d2gt_b44378218ce0
tags: ["SMB mount", "file I/O benchmark", "os.walk", "minimal vfs", "commandrun"]
timestamp: 2026-11-10T04:13:13.996859+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

Mounted an SMB share and benchmarked sequential small-file reads against two mount points. The AI share with fruit/streams and spotlight read 544 files in 22.9s, while the minimal vfs mount read the same 544 files in 24.9s, indicating comparable read performance between the two configurations.

## Facts
- Mounted //davec@SAMBA/aitest on /private/tmp/aitest using smbfs, confirmed by mount | grep aitest
- Python script walked both directories and read the first 4096 bytes of each file, tolerating OSError
- [AI] share (fruit/streams, spotlight): 544 files read in 22.9s
- [aitest] same dir, minimal vfs: 544 files read in 24.9s
- Both directories contain identical 544 files; command exit code 0 with no error

## Concepts
- SMB mount
- file I/O benchmark
- os.walk
- minimal vfs

## Files
- `/tmp/aitest`
- `/Volumes/ai/ollama/.ollama/models`

_Importance: 5 · Confidence: 1_
