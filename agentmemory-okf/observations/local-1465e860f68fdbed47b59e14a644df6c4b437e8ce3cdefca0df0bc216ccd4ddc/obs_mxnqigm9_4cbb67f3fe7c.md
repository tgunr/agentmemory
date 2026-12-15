---
type: CommandRun
title: Inspect extended file attributes via SSH
description: Checking xattrs on a BMP file on remote host 10.1.2.1
resource: agentmemory://observation/obs_mxnqigm9_4cbb67f3fe7c
tags: ["extended file attributes", "xattrs", "macOS metadata", "bplist", "rmlint", "commandrun"]
timestamp: 2026-12-14T20:38:00.609534+00:00
source: agentmemory
session_id: local-1465e860f68fdbed47b59e14a644df6c4b437e8ce3cdefca0df0bc216ccd4ddc
importance: 3
confidence: 1
---
# Summary

The user executed a remote Python script via SSH to list and print the values of extended attributes (xattrs) for a specific BMP file. This was likely done to investigate file metadata, potential corruption, or specific OS-originated tags (macOS/AFP).

## Facts
- Target file: /beta/design/Laser/Panels/Categories/Flow/Flow Aspire.bmp
- Extended attributes found: user.rmlint.blake2b.cksum, user.rmlint.blake2b.mtime, user.DosStream.AFP_AfpInfo:$DATA, user.DOSATTRIB, user.DosStream.com.apple.metadata:_kMDItemUserTags:$DATA
- Attributes include rmlint checksums and macOS/Apple metadata (bplist)

## Concepts
- extended file attributes
- xattrs
- macOS metadata
- bplist
- rmlint

## Files
- `/beta/design/Laser/Panels/Categories/Flow/Flow Aspire.bmp`

_Importance: 3 · Confidence: 1_
