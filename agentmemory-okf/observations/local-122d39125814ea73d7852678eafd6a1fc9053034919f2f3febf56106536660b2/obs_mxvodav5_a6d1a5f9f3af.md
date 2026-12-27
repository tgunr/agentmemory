---
type: CommandRun
title: Himalaya email envelope list retrieved
description: Listed 25 envelopes from default account via terminal
resource: agentmemory://observation/obs_mxvodav5_a6d1a5f9f3af
tags: ["himalaya email CLI", "envelope list", "IMAP", "commandrun"]
timestamp: 2026-12-20T10:00:10.044499+00:00
source: agentmemory
session_id: local-122d39125814ea73d7852678eafd6a1fc9053034919f2f3febf56106536660b2
importance: 3
confidence: 1
---
# Summary

The terminal ran himalaya to list email envelopes from the default account, displaying a formatted table of recent messages. Most emails were from 2026-12-20 with some from 2026-12-19, including shopping notifications, system monitoring alerts from root, and service updates. Output was truncated after about 18 entries.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25 piped to head -60
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Emails dated 2026-12-20 and 2026-12-19 with timezone offsets (-06:00, -05:00, +00:00)
- Senders include Amazon.com, Apple, Cloudflare, Harvey Tools, Wikiloc, Ollama, Quora, root
- Email IDs range from 369770 down to 369751+ in truncated output
- Output truncated after approximately 18 rows

## Concepts
- himalaya email CLI
- envelope list
- IMAP

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
