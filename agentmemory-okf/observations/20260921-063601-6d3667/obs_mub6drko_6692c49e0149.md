---
type: CommandRun
title: Investigate iCloud CloudDocs directory structure
description: Remote SSH command to locate Documents folder and CloudDocs config
resource: agentmemory://observation/obs_mub6drko_6692c49e0149
tags: ["iCloud Drive", "CloudDocs", "macOS file system", "Spotlight indexing", "plist configuration", "commandrun"]
timestamp: 2026-09-21T11:42:08.083529+00:00
source: agentmemory
session_id: 20260921_063601_6d3667
importance: 4
confidence: 1
---
# Summary

The user executed a series of diagnostic commands via SSH to locate a specific "Documents" folder within the iCloud Drive (CloudDocs) path and to inspect system configuration files. This helps verify the exact path and existence of files that may be causing issues with file discovery or synchronization.

## Facts
- The directory "/Users/davec/Library/Mobile Documents/com~apple~CloudDocs/Documents" exists.
- The "Documents" directory is owned by davec/staff with permissions drwx------.
- Found multiple CloudDocs configuration plists in ~/Library/Application Support/CloudDocs/.
- mdfind returned no results for 'Documents 2'.

## Concepts
- iCloud Drive
- CloudDocs
- macOS file system
- Spotlight indexing
- plist configuration

## Files
- `/Users/davec/Library/Mobile Documents/com~apple~CloudDocs/Documents`
- `/Users/davec/Library/Application Support/CloudDocs/pkg_extensions.plist`
- `/Users/davec/Library/Application Support/CloudDocs/telemetry-enablement.plist`
- `/Users/davec/Library/Application Support/CloudDocs/server-conflig.plist`

_Importance: 4 · Confidence: 1_
