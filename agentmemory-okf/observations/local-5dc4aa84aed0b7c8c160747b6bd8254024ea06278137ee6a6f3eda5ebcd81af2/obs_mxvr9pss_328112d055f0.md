---
type: CommandRun
title: Bulk dedup of /Users/davec/Documents replacing duplicates with symlinks
description: Python script run via execute_code; found 2275 duplicate groups and created 3169 symlinks with no errors
resource: agentmemory://observation/obs_mxvr9pss_328112d055f0
tags: ["duplicate file detection", "SHA-256 hashing", "symlink replacement", "os.walk file traversal", "zero-byte file handling", "commandrun"]
timestamp: 2026-12-20T11:21:21.626307+00:00
source: agentmemory
session_id: local-5dc4aa84aed0b7c8c160747b6bd8254024ea06278137ee6a6f3eda5ebcd81af2
importance: 7
confidence: 1
---
# Summary

A Python deduplication script scanned the user's Documents folder, identified duplicates by size and SHA-256, and replaced 3169 duplicate files with symlinks to canonical copies. The zero-byte handling is risky: all empty files collapsed onto one canonical path, which could break applications expecting real files (Quicken, Numbers, Scrivener, 1Password keychain data).

## Facts
- Script walked /Users/davec/Documents with os.walk, skipping .DS_Store and existing symlinks, grouped regular files by size, then verified SHA-256 hashes in 65536-byte chunks to confirm true duplicates.
- 2275 duplicate groups found, 3169 symlinks created, errors list empty.
- Canonical preference: filename not ending in " 2", no "copy" in name, then shorter path length, then alphabetical order.
- Each duplicate was removed with os.remove and replaced by an absolute symlink to the canonical file.
- Zero-byte files were treated as duplicates and symlinked to a single canonical, e.g. empty preview.jpg, docs.checksum, and enclosure.gcode.tmp files all pointed to /Users/davec/Documents/Finance/Quicken Data.qdfm/Contents/Quotes (size 0).
- Output details were truncated, so the full per-file mapping is not visible in the observation.

## Concepts
- duplicate file detection
- SHA-256 hashing
- symlink replacement
- os.walk file traversal
- zero-byte file handling

## Files
- `/Users/davec/Documents`
- `/Users/davec/Documents/Finance/Quicken Data.qdfm/Contents/Quotes`

_Importance: 7 · Confidence: 1_
