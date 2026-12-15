---
type: discovery
title: Discover apple-mail skill capabilities
description: Inspection of the apple-mail skill definition and operational constraints
resource: agentmemory://observation/obs_mxlx2b7t_3e312ad45e3f
tags: ["on-disk mail storage", ".emlx files", "grep search patterns", "macOS file system", "Apple Mail storage layout", "discovery"]
timestamp: 2026-12-13T14:05:52.073110+00:00
source: agentmemory
session_id: local-c7f7a1705115af583b21663e86ab7b46fe3ea70c1bb6f653b4d5c116c864706a
importance: 5
confidence: 1
---
# Summary

The agent discovered the documentation for the 'apple-mail' skill, which provides a reliable way to search mail content by grepping on-disk .emlx files. This method bypasses common failures in AppleScript and Spotlight indexing but requires specific execution patterns like single-term searches.

## Facts
- The skill searches and reads Apple Mail messages directly from the on-disk data store (e.g., ~/Library/Mail/V10/).
- Avoids AppleScript, Himalaya CLI, and Spotlight (mdfind) which are unreliable or do not index message content.
- Message files are stored as .emlx files in a nested directory structure under account-specific UUID folders.
- Grep must be run with a single term per invocation to avoid exit code 255 errors.
- Searching requires checking multiple spelling variants (e.g., 'print head', 'print-head', 'printhead') due to grep's literal nature.

## Concepts
- on-disk mail storage
- .emlx files
- grep search patterns
- macOS file system
- Apple Mail storage layout

## Files
- `~/Library/Mail/V10/`

_Importance: 5 · Confidence: 1_
