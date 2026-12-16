---
type: discovery
title: Discovery of apple-mail skill details
description: Investigating on-disk Apple Mail message access
resource: agentmemory://observation/obs_mxeropwu_00f5da755074
tags: ["on-disk mail storage", ".emlx files", "Apple Mail directory structure", "grep search pattern", "macOS mail storage", "discovery"]
timestamp: 2026-12-08T14:00:56.622541+00:00
source: agentmemory
session_id: local-bb8f3197a4613591e7fcf7216586d0dbca94cf26dce34174ca99f566ede2ad9a
importance: 5
confidence: 1
---
# Summary

The user discovered the 'apple-mail' skill, which provides a method for searching and reading Apple Mail messages directly from the on-disk storage. This method bypasses the unreliability of AppleScript and the indexing limitations of Spotlight by using grep on .emlx files.

## Facts
- Apple Mail messages are stored as .emlx files in ~/Library/Mail/V10/<ACCOUNT-UUID>/<MAILBOX>.mbox/Data/...
- Standard AppleScript queries often hang on large mailboxes; on-disk grep is the reliable fallback.
- Spotlight (mdfind) does not index Mail message content.
- Searching via grep requires one term per invocation; batching terms in a loop causes exit code 255.
- Accounts can be enumerated via osascript: 'tell application \"Mail\" to get name of every account'.

## Concepts
- on-disk mail storage
- .emlx files
- Apple Mail directory structure
- grep search pattern
- macOS mail storage

## Files
- `~/Library/Mail/V10/`

_Importance: 5 · Confidence: 1_
