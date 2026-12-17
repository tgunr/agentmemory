---
type: CommandRun
title: Search for Documents 2 and iCloud configuration
description: Investigating local and iCloud storage paths for "Documents 2"
resource: agentmemory://observation/obs_mub66t9s_82bee27d557a
tags: ["iCloud Drive", "macOS file system", "symlinks", "CloudDocs", "commandrun"]
timestamp: 2026-09-21T11:36:43.691739+00:00
source: agentmemory
session_id: 20260921_063601_6d3667
importance: 3
confidence: 1
---
# Summary

The agent attempted to locate a directory named "Documents 2" by scanning the home directory, iCloud Drive root, and checking iCloud managed preference plists. The search yielded no direct matches for "Documents 2", though it confirmed the standard Documents folder is symlinked to the home directory.

## Facts
- Search for "Documents 2" using find command returned no results within depth 3 of home directory.
- iCloud Drive root contains a symlink: Documents -> /Users/davec/Documents.
- No specific "Documents 2" folder or iCloud management plist data was found in the initial scan.

## Concepts
- iCloud Drive
- macOS file system
- symlinks
- CloudDocs

## Files
- `/Users/davec/Documents`

_Importance: 3 · Confidence: 1_
