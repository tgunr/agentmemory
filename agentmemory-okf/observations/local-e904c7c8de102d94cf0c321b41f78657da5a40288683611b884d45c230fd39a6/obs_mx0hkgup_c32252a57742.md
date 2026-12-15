---
type: discovery
title: Skill Discovery: apple-mail
description: Detailed documentation for searching and reading Apple Mail messages on disk
resource: agentmemory://observation/obs_mx0hkgup_c32252a57742
tags: ["on-disk mail storage", ".emlx files", "Apple Mail file structure", "grep search patterns", "discovery"]
timestamp: 2026-11-28T14:08:55.633564+00:00
source: agentmemory
session_id: local-e904c7c8de102d94cf0c321b41f78657da5a40288683611b884d45c230fd39a6
importance: 5
confidence: 1
---
# Summary

The user discovered the 'apple-mail' skill, which provides a robust method for searching mail via on-disk .emlx files. This is a fallback mechanism for when high-level APIs like AppleScript or IMAP are slow, disconnected, or return incomplete results.

## Facts
- The skill 'apple-mail' allows direct on-disk access to Apple Mail messages, bypassing unreliable IMAP, AppleScript, or MCP connections.
- Mail messages are stored as .emlx files in ~/Library/Mail/V10/<ACCOUNT-UUID>/<MAILBOX>.mbox/Data/.../Messages/.
- Searching must be done via literal grep; multi-term loops over the V10 directory tend to fail with exit code 255.
- The recommended pattern is to run sequential, single-term grep commands or use the helper script `scripts/grep_mail.sh`.
- Spotlight (mdfind) does not index Mail message content.

## Concepts
- on-disk mail storage
- .emlx files
- Apple Mail file structure
- grep search patterns

## Files
- `~/Library/Mail/V10/`
- `scripts/grep_mail.sh`

_Importance: 5 · Confidence: 1_
