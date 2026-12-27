---
type: CommandRun
title: Himalaya Gmail INBOX envelope search
description: Searched Gmail INBOX for emails after 2026-12-21 via himalaya CLI
resource: agentmemory://observation/obs_my2l03ni_8878bf0ef3d4
tags: ["himalaya CLI", "email envelope search", "Gmail IMAP", "commandrun"]
timestamp: 2026-12-25T06:00:18.558495+00:00
source: agentmemory
session_id: local-23d62bf7fa372d39481ea186ff821bdd31102f66618e0d8fa75adcaca4eec9b6
importance: 3
confidence: 1
---
# Summary

Ran himalaya CLI to search Gmail INBOX envelopes for messages after Dec 21, 2026, limited to 60 results. The search succeeded and returned a table of email metadata including IDs, flags, subjects, senders, dates, and sizes. Most results were thread replies about "Hermes Agent" from davec@mac.com, with a few flagged newsletters and digests mixed in.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail -m INBOX -s 60 "after 2026-12-21"
- Tool: terminal, task_id: cron:4146a8cc1cca:b81bc5a62d2f46f38c0c06cb076a4b2a, duration: 1291ms
- Status: ok, no error
- Results included multiple "Re: Hermes Agent" emails from davec@mac.com dated Dec 24, 2026
- Flagged emails (*) from Ground News, Kilo, and Quora Digest dated Dec 24-25, 2026
- Output truncated after showing email IDs 115026 down to 115014

## Concepts
- himalaya CLI
- email envelope search
- Gmail IMAP

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
