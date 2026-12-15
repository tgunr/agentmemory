---
type: discovery
title: Skill Discovery: apple-mail
description: Details on searching and reading Apple Mail on-disk data
resource: agentmemory://observation/obs_muevxr6c_6f13bfad27cf
tags: ["on-disk mail storage", "emlx files", "grep search patterns", "macOS Mail directory structure", "MIME decoding", "discovery"]
timestamp: 2026-09-24T02:00:49.616639+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260923_210032
importance: 5
confidence: 1
---
# Summary

The agent discovered the `apple-mail` skill, which provides a robust method for querying Apple Mail by searching the local file system. This bypasses common failures in AppleScript and IMAP-based tools by targeting the `~/Library/Mail/V10/` directory directly.

## Facts
- Direct on-disk access to Mail messages via `~/Library/Mail/V10/` is more reliable than AppleScript, IMAP, or Spotlight.
- Messages are stored as `.emlx` files nested within account-specific UUID directories.
- Searching requires literal `grep` calls; multi-term loops over the Mail directory frequently fail with exit code 255.
- The `apple-mail` skill recommends running one term per `grep` invocation to avoid timeouts and crashes.
- `.emlx` files contain a raw byte length header, a blank line, the MIME message, and an Apple plist tail.

## Concepts
- on-disk mail storage
- emlx files
- grep search patterns
- macOS Mail directory structure
- MIME decoding

## Files
- `~/Library/Mail/V10/`

_Importance: 5 · Confidence: 1_
