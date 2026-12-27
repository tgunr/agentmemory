---
type: CommandRun
title: himalaya envelope search on Gmail INBOX
description: Searched Gmail INBOX for emails dated 2026-12-25 using himalaya CLI
resource: agentmemory://observation/obs_my3dy2mm_cdd0465ff943
tags: ["himalaya email client", "IMAP envelope search", "Gmail", "commandrun"]
timestamp: 2026-12-25T19:30:32.782245+00:00
source: agentmemory
session_id: local-1b4cb4dc1958ba5cf9f0c2be665b2ecc74c9bbcc5b346a786651d8804eb4224f
importance: 3
confidence: 1
---
# Summary

Ran a himalaya CLI command to search the Gmail INBOX for messages dated December 25, 2026, limiting results to 3. The search succeeded and returned envelope metadata including sender, recipient, subject, date, size, and flags for three messages, two of which are replies about "Hermes Agent" and one is a GitHub PR notification.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail -m INBOX -s 3 --json "date 2026-12-25"
- Status: ok, exit code 0, no error
- Returned 3 email envelopes with JSON output
- Two emails from davec@mac.com with subject "Re: Hermes Agent"
- One GitHub notification about PR #2689 "Adds Kilo Code gateway provider" from notifications@github.com

## Concepts
- himalaya email client
- IMAP envelope search
- Gmail

_Importance: 3 · Confidence: 1_
