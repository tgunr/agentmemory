---
type: CommandRun
title: Himalaya email sender analysis across default and gmail accounts
description: Searched envelopes after 2026-12-15 and counted top senders per account
resource: agentmemory://observation/obs_mxzmxnfp_a0ddd74848c6
tags: ["Himalaya CLI email client", "email envelope search", "sender frequency analysis", "shell pipeline text processing", "commandrun"]
timestamp: 2026-12-23T04:31:04.933455+00:00
source: agentmemory
session_id: local-84feabe26f761f2572d6174ea321f96b60a6b2bed2db5e61e82b8f15bf31d5f5
importance: 4
confidence: 1
---
# Summary

A terminal command used himalaya to search email envelopes from two accounts (default and gmail) for messages after 2026-12-15, then extracted and counted sender frequencies. The default account shows heavy correspondence with davec@carltontc.com (66 messages), while gmail shows davec@mac.com leading with 24 messages. This provides a snapshot of email volume by sender across both accounts for the specified date range.

## Facts
- Tool: terminal, duration 4124ms, status ok, no error
- Command searched himalaya envelopes for accounts "default" and "gmail" with page-size 300, filter "after 2026-12-15"
- Output parsed sender field (4th column delimited by ┆), counted unique senders sorted by frequency
- Default account top sender: davec@carltontc.com (66 emails), followed by root, KSGadgets, Amazon.com (10 each)
- Gmail account top sender: davec@mac.com (24 emails), followed by Quora Digest (17), Google Payments (8)
- Task ID: cron:4146a8cc1cca:dc186ad8f37945b99bb07ec80d7a0cf4

## Concepts
- Himalaya CLI email client
- email envelope search
- sender frequency analysis
- shell pipeline text processing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
