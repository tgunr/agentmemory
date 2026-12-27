---
type: CommandRun
title: List Gmail INBOX emails via himalaya CLI
description: Ran himalaya envelope list to fetch 20 recent emails from Gmail INBOX
resource: agentmemory://observation/obs_mxvpg3xm_ba7690c21211
tags: ["himalaya CLI", "email envelope listing", "Gmail INBOX", "command line email client", "commandrun"]
timestamp: 2026-12-20T10:30:20.644678+00:00
source: agentmemory
session_id: local-fc2b3df2248f135e86f2651144f1c61ada0382d2c646adc92763aaf90aa1c29f
importance: 3
confidence: 1
---
# Summary

Ran himalaya CLI to list 20 emails from Gmail INBOX. The output shows a thread of "Re: Hermes Agent" emails dominating the inbox, along with promotional and notification emails from various senders. All emails are marked with a flag.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail -m INBOX -s 20 -w 200 | head -40
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Email IDs range from 114768 to 114792
- All emails marked with "*" flag
- Dominant thread: "Re: Hermes Agent" from davec@mac.com spanning multiple days
- Other senders: Harvey Tools, Quora Digest, Ollama, Apple, Ground News
- Notable subjects include "Meta's 30B Muse Glimmer 1.5 is available on Ollama" and "Your Apple Account has been unlocked"

## Concepts
- himalaya CLI
- email envelope listing
- Gmail INBOX
- command line email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
