---
type: discovery
title: Explore filesystem and iCloud Drive paths
description: Investigating directory structures for Documents and iCloud
resource: agentmemory://observation/obs_mub66brn_ef76aed4440a
tags: ["macOS filesystem", "iCloud Drive", "symlink", "discovery"]
timestamp: 2026-09-21T11:36:21.009613+00:00
source: agentmemory
session_id: 20260921_063601_6d3667
importance: 3
confidence: 1
---
# Summary

The agent performed a series of directory listings to locate the physical paths for the user's Documents folder and iCloud Drive. This helps clarify the relationship between local files and iCloud-synced files on macOS.

## Facts
- The user's home directory contains a 'Documents' folder.
- An 'icloud' symlink exists in the home directory pointing to /Users/davec/Library/Mobile Documents/com~apple~CloudDocs
- The iCloud Drive root contains a symlink 'Documents' pointing back to /Users/davec/Documents

## Concepts
- macOS filesystem
- iCloud Drive
- symlink

## Files
- `/Users/davec/Documents`
- `/Users/davec/Library/Mobile Documents/com~apple~CloudDocs`

_Importance: 3 · Confidence: 1_
