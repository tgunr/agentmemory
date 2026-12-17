---
type: CommandRun
title: Investigate CloudDocs and iCloud directory structures
description: Attempting to locate CloudDocs containers and iCloud Drive metadata
resource: agentmemory://observation/obs_mub673jo_ffe6e789cecc
tags: ["iCloud Drive filesystem", "macOS Sandboxing", "CloudDocs container", "Spotlight indexing", "commandrun"]
timestamp: 2026-09-21T11:36:57.007599+00:00
source: agentmemory
session_id: 20260921_063601_6d3667
importance: 3
confidence: 1
---
# Summary

The agent attempted to probe the filesystem for iCloud Drive and CloudDocs related directories to understand the local storage structure. The output indicates that the expected directories were either empty, inaccessible, or did not exist at the specified paths.

## Facts
- Command attempted to list CloudDocs container directories, session files, and iCloud plist files.
- Command attempted to use mdfind to locate 'Documents 2' via Spotlight.
- The command returned only the header "=== CloudDocs container ===", suggesting no files were found or permissions prevented listing.

## Concepts
- iCloud Drive filesystem
- macOS Sandboxing
- CloudDocs container
- Spotlight indexing

## Files
- `~/Library/Containers/com.apple.icloud.apps.osx.clouddocuments/Data/Library/Application Support/CloudDocs/`
- `~/Library/Mobile Documents`

_Importance: 3 · Confidence: 1_
