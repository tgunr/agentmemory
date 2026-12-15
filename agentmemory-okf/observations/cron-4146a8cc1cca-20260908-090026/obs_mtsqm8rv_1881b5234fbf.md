---
type: discovery
title: Skill Discovery: apple-mail
description: Documentation for searching and reading Apple Mail messages on disk
resource: agentmemory://observation/obs_mtsqm8rv_1881b5234fbf
tags: ["Apple Mail on-disk storage", ".emlx files", "MIME decoding", "AppleScript automation", "grep search patterns", "discovery"]
timestamp: 2026-09-08T14:00:58.598724+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_090026
importance: 5
confidence: 1
---
# Summary

The agent discovered the 'apple-mail' skill, which provides a robust method for searching and reading Apple Mail messages by directly querying the on-disk .emlx files. This bypasses common failures in AppleScript, IMAP clients, and Spotlight indexing.

## Facts
- Direct on-disk access to ~/Library/Mail/V10/ is more reliable than AppleScript, Himalaya CLI, or Spotlight.
- Messages are stored as individual .emlx files within nested directories under account UUIDs.
- Searching requires sequential, single-term grep calls to avoid exit code 255 errors.
- AppleScript 'tell application "Mail"' often hangs on large mailboxes, but 'get name of every account' is fast.
- An .emlx file contains a raw byte length header, a MIME message, and an Apple plist tail.

## Concepts
- Apple Mail on-disk storage
- .emlx files
- MIME decoding
- AppleScript automation
- grep search patterns

## Files
- `~/Library/Mail/V10/`

_Importance: 5 · Confidence: 1_
