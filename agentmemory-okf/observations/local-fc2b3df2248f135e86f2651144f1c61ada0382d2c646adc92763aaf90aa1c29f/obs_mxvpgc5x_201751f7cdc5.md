---
type: CommandRun
title: List Gmail INBOX emails via himalaya CLI
description: Ran himalaya envelope list for account gmail, page 2 of 25
resource: agentmemory://observation/obs_mxvpgc5x_201751f7cdc5
tags: ["himalaya email CLI", "IMAP envelope listing", "Gmail INBOX", "commandrun"]
timestamp: 2026-12-20T10:30:31.312024+00:00
source: agentmemory
session_id: local-fc2b3df2248f135e86f2651144f1c61ada0382d2c646adc92763aaf90aa1c29f
importance: 2
confidence: 1
---
# Summary

A terminal command listed the second page of 25 emails from the Gmail INBOX using the himalaya CLI envelope subcommand. The output was a formatted table showing ID, flags, subject, sender, date, and size, dominated by a thread titled "Re: Hermes Agent" from davec@mac.com alongside various newsletter and digest emails from December 19, 2026.

## Facts
- Command: himalaya envelope list --account gmail -m INBOX -s 25 -p 2 -w 200
- Output displayed 20 emails from Gmail INBOX, mostly dated 2026-12-19
- Multiple emails with subject "Re: Hermes Agent" from davec@mac.com
- Other senders included Quora Digest, Trending on Nextdoor, Gridfinity Generator, Atomm, Greenlite Holdings, Quora Suggested Spaces, VoIP.ms
- Email sizes ranged from 3.79 KiB to 99.49 KiB
- Dates spanned timezones -06:00, +00:00, and -05:00

## Concepts
- himalaya email CLI
- IMAP envelope listing
- Gmail INBOX

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
