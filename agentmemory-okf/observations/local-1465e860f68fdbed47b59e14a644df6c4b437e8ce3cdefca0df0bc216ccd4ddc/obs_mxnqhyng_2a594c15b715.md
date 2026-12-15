---
type: CommandRun
title: Inspect macOS file metadata tags
description: Extracting user tags from a BMP file using xattr and python
resource: agentmemory://observation/obs_mxnqhyng_2a594c15b715
tags: ["macOS extended attributes", "xattr", "binary plist", "com.apple.metadata:_kMDItemUserTags", "commandrun"]
timestamp: 2026-12-14T20:37:37.324437+00:00
source: agentmemory
session_id: local-1465e860f68fdbed47b59e14a644df6c4b437e8ce3cdefca0df0bc216ccd4ddc
importance: 3
confidence: 1
---
# Summary

The user executed a complex shell command combining xattr and a Python snippet to decode binary plist metadata. This successfully retrieved the macOS user tags associated with the specific BMP file.

## Facts
- File path: /Volumes/beta/design/Laser/Panels/Categories/Flow/Flow Aspire.bmp
- Metadata type: com.apple.metadata:_kMDItemUserTags
- Tags found: ['Red\n6', 'Gray\n1']
- The data was stored as a binary plist (bplist00)

## Concepts
- macOS extended attributes
- xattr
- binary plist
- com.apple.metadata:_kMDItemUserTags

## Files
- `/Volumes/beta/design/Laser/Panels/Categories/Flow/Flow Aspire.bmp`

_Importance: 3 · Confidence: 1_
