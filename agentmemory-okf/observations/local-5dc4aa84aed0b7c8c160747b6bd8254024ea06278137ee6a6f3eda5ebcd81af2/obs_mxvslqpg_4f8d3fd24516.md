---
type: CommandRun
title: Python script scanned 65,572 files in Documents directory
description: Checked for com.apple.fileprovider xattr and zero-length files
resource: agentmemory://observation/obs_mxvslqpg_4f8d3fd24516
tags: ["macOS extended attributes (xattr)", "file system scanning", "zero-length files", "commandrun"]
timestamp: 2026-12-20T11:58:42.289408+00:00
source: agentmemory
session_id: local-5dc4aa84aed0b7c8c160747b6bd8254024ea06278137ee6a6f3eda5ebcd81af2
importance: 5
confidence: 1
---
# Summary

A Python script walked /Users/davec/Documents scanning 65,572 files for the com.apple.fileprovider extended attribute and zero-length files. No fileprovider attributes were found, but 165 zero-length files were identified, mostly 1Password tombstones and .localized files. The scan also cataloged the top macOS extended attributes across the filesystem.

## Facts
- Total files scanned: 65572
- Files with com.apple.fileprovider extended attribute: 0
- Zero-length files found: 165
- Most common extended attributes: com.apple.FinderInfo (17760), com.apple.metadata:_kMDItemUserTags (17545), com.apple.provenance (8842)
- Command exit code: 0, auto-approved via saved 'always' approval

## Concepts
- macOS extended attributes (xattr)
- file system scanning
- zero-length files

## Files
- `/Users/davec/Documents`

_Importance: 5 · Confidence: 1_
