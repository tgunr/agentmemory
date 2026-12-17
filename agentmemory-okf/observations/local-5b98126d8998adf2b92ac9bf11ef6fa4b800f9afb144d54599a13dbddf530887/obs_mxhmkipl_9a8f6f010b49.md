---
type: discovery
title: Discovery of apple-mail skill and on-disk storage structure
description: Detailed documentation of Apple Mail data retrieval methods
resource: agentmemory://observation/obs_mxhmkipl_9a8f6f010b49
tags: ["on-disk mail storage", ".emlx files", "Apple Mail data structure", "grep search patterns", "macOS file system", "discovery"]
timestamp: 2026-12-10T14:01:01.113916+00:00
source: agentmemory
session_id: local-5b98126d8998adf2b92ac9bf11ef6fa4b800f9afb144d54599a13dbddf530887
importance: 5
confidence: 1
---
# Summary

The user discovered the 'apple-mail' skill which provides a reliable way to search and read mail by accessing the on-disk .emlx files. The documentation highlights critical pitfalls like AppleScript timeouts and the necessity of sequential, single-term grep operations to avoid process crashes.

## Facts
- Apple Mail messages are stored as .emlx files in ~/Library/Mail/V10/.
- Standard AppleScript and mcp__apple_mcp__mail methods are unreliable/slow for large mailboxes.
- Spotlight (mdfind) does not index mail message content.
- Searching requires literal grep on the on-disk .emlx files.
- Grep loops over the entire V10 directory often fail with exit code 255; single-term searches are required.
- Account UUIDs can be mapped via AppleScript or by inspecting ~/Library/Mail/V10/.

## Concepts
- on-disk mail storage
- .emlx files
- Apple Mail data structure
- grep search patterns
- macOS file system

## Files
- `~/Library/Mail/V10/`

_Importance: 5 · Confidence: 1_
