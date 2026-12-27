---
type: CommandRun
title: Himalaya Gmail envelope search after 2026-12-22
description: Terminal command listing recent Gmail messages via himalaya CLI
resource: agentmemory://observation/obs_my1d2gb0_b1c95e1c9e12
tags: ["himalaya email CLI", "Gmail envelope search", "IMAP email client", "commandrun"]
timestamp: 2026-12-24T09:30:25.164493+00:00
source: agentmemory
session_id: local-6b77848c70b00a6854819f4b3a7b37379491b644701a62d5b5334a7b63fd19f8
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search a Gmail account for message envelopes after December 22, 2026. The query completed successfully in 959ms and returned a formatted table of recent messages showing ID, flags, subject, sender, date, and size. Notable results included a Plex sign-in alert, multiple Re: Hermes Agent threads, and various newsletters and digests.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search -s 50 --account gmail "after 2026-12-22" 2&1 | head -60
- Tool: terminal, duration 959ms, status ok, error_message null
- Search limited to 50 results with head -60 truncation
- Results included emails from Plex, davec@mac.com, Quora Digest, Ground News, Grok Bot, fduncanh, and Quora Suggested Spaces dated Dec 23-24, 2026
- Flagged messages (*) included Plex sign-in, Quora Digest flight attendant question, Miss America 1924 photo, Aquamacs 4.0 beta, Ground News daily, Grok Bot trial, and Trump/Hegseth TIME report
- Email IDs observed: 114969 through 114980

## Concepts
- himalaya email CLI
- Gmail envelope search
- IMAP email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
