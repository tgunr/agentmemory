---
type: discovery
title: Skill Discovery: apple-mail
description: Details on searching and reading Apple Mail messages on disk
resource: agentmemory://observation/obs_mx3c4wsx_c266969aa018
tags: ["on-disk mail storage", ".emlx files", "Apple Mail directory structure", "grep search patterns", "AppleScript automation", "discovery"]
timestamp: 2026-11-30T14:00:10.257219+00:00
source: agentmemory
session_id: local-c14787bcb7fb73bf86111f675c9a0b155fe83c678631300fda8215ca3a231b33
importance: 5
confidence: 1
---
# Summary

The agent discovered the `apple-mail` skill, which provides a method for searching Apple Mail messages by directly querying the on-disk `.emlx` files. This bypasses common issues with AppleScript timeouts and Spotlight indexing limitations.

## Facts
- Direct disk access to `~/Library/Mail/V10/` is more reliable than AppleScript, CLI tools, or Spotlight.
- Mail messages are stored as `.emlx` files in a nested directory structure under account UUIDs.
- Searching requires sequential, single-term `grep -ril` commands; multi-term loops cause exit code 255.
- `grep` is literal; must search variants (e.g., "print head", "print-head", "printhead") to ensure coverage.
- `osascript` can be used to enumerate account names quickly, even when message counts hang.

## Concepts
- on-disk mail storage
- .emlx files
- Apple Mail directory structure
- grep search patterns
- AppleScript automation

## Files
- `~/Library/Mail/V10/`

_Importance: 5 · Confidence: 1_
