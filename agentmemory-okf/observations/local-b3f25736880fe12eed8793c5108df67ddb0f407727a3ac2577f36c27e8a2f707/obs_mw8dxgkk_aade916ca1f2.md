---
type: CommandRun
title: Deleted 33 NFD/NFC filename duplicate files via SSH
description: Remote Python script on root@10.1.2.1 deduplicated Unicode-normalized files
resource: agentmemory://observation/obs_mw8dxgkk_aade916ca1f2
tags: ["Unicode normalization NFD/NFC", "file deduplication", "SHA256 hash verification", "SSH remote command execution", "commandrun"]
timestamp: 2026-11-08T22:09:30.401335+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 5
confidence: 1
---
# Summary

A remote command SSHed into root@10.1.2.1 and executed a Python script that found files with NFD-normalized filenames identical to their NFC-normalized counterparts. All 33 duplicate pairs were hash-verified and the NFD versions were deleted, with no errors or content mismatches reported.

## Facts
- SSH connected to root@10.1.2.1 with ConnectTimeout=8
- Python script read /tmp/design-nfd-list.txt and compared NFD vs NFC filename pairs
- Files were verified identical via SHA256 hash before deletion
- 33 identical NFD-named files were deleted; 0 different-content files, 0 skipped, 0 errors
- Deleted paths written to /tmp/nfd-duplicates-deleted.txt
- Exit code 0

## Concepts
- Unicode normalization NFD/NFC
- file deduplication
- SHA256 hash verification
- SSH remote command execution

## Files
- `/tmp/design-nfd-list.txt`
- `/tmp/nfd-duplicates-deleted.txt`

_Importance: 5 · Confidence: 1_
