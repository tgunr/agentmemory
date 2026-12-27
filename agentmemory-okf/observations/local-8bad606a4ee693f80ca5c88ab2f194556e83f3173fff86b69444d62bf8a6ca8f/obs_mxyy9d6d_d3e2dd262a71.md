---
type: CommandRun
title: Listed page 2 of emails via himalaya CLI
description: Ran himalaya envelope list for default and gmail accounts, page 2, size 20
resource: agentmemory://observation/obs_mxyy9d6d_d3e2dd262a71
tags: ["himalaya CLI", "email envelope listing", "IMAP client", "commandrun"]
timestamp: 2026-12-22T17:00:21.109967+00:00
source: agentmemory
session_id: local-8bad606a4ee693f80ca5c88ab2f194556e83f3173fff86b69444d62bf8a6ca8f
importance: 4
confidence: 1
---
# Summary

A terminal command listed page 2 of email envelopes for two himalaya accounts (default and gmail), returning 20 messages per account. The command completed successfully in 2642 ms with no errors. The output includes promotional emails, cron job notifications, and transactional messages from various senders.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page 2 --page-size 20 and same for --account gmail
- Tool: terminal, task_id: cron:4146a8cc1cca:fbdbd010bed34cb29b6f0a386049d2b1, duration: 2642 ms
- Status: ok, no error, output truncated after 25 email rows
- Sample subjects include Titaner knives, Harbor Freight alert, Snapmaker PLA, PVE syncoid cron jobs, USPS Informed Delivery, Robinhood transfer
- Email IDs shown range from ~369958 down to 369942 on page 2

## Concepts
- himalaya CLI
- email envelope listing
- IMAP client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
