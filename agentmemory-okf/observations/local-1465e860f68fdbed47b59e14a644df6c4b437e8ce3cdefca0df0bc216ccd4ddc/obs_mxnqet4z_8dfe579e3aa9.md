---
type: CommandRun
title: Grep for Finder tags implementation
description: Searching retag_finder_tags_1_1.py for macOS metadata handling
resource: agentmemory://observation/obs_mxnqet4z_8dfe579e3aa9
tags: ["macOS extended attributes", "xattr", "Finder tags", "com.apple.metadata:_kMDItemUserTags", "plistlib", "commandrun"]
timestamp: 2026-12-14T20:35:10.211573+00:00
source: agentmemory
session_id: local-1465e860f68fdbed47b59e14a644df6c4b437e8ce3cdefca0df0bc216ccd4ddc
importance: 5
confidence: 1
---
# Summary

A grep search was performed on retag_finder_tags_1_1.py to identify how macOS Finder tags and extended attributes are manipulated. The output reveals the use of xattr and plistlib for managing metadata.

## Facts
- The script uses 'xattr' to interact with macOS extended attributes.
- Finder tags are stored in 'com.apple.metadata:_kMDItemUserTags'.
- Implementation uses plistlib.loads to parse tag data.
- The script includes functions: get_finder_tags, set_finder_tags, and set_text_xattr.

## Concepts
- macOS extended attributes
- xattr
- Finder tags
- com.apple.metadata:_kMDItemUserTags
- plistlib

## Files
- `/Volumes/beta/design/misc/misc/retag_finder_tags_1_1.py`

_Importance: 5 · Confidence: 1_
