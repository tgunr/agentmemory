---
type: CommandRun
title: Listed trash emails for default and gmail accounts via himalaya
description: Routine inspection of recent trashed messages across two email accounts
resource: agentmemory://observation/obs_mxvuvdmc_83eb482bc62a
tags: ["himalaya CLI email client", "IMAP trash folder management", "email envelope listing", "commandrun"]
timestamp: 2026-12-20T13:02:11.122223+00:00
source: agentmemory
session_id: local-5885d6c4c156375d12905f09440756c8fa3cab2cc0e6d973a35cb55368b0f168
importance: 2
confidence: 1
---
# Summary

Ran a shell loop to inspect recent trash folder contents for two email accounts (default and gmail) using the himalaya CLI email client. The output displays message IDs, flags, subjects, senders, dates, and sizes, providing visibility into recently deleted mail across both accounts.

## Facts
- Command used himalaya envelope list with --account default and --account gmail, --mailbox Trash, --page-size 10
- Default account trash shows 10 messages from 2026-12-17 to 2026-12-19, including senders like AAA, USAA, USPS, Work Sharp, Wefunder, VEVOR
- Gmail account trash shows at least 6 visible messages from 2026-12-16 to 2026-12-20, including Internxt, VoIP.ms, Quora Digest, Samuel Bronson, and davec@mac.com
- Output was truncated at 200 characters per line via cut -c1-200 and limited to last 15 lines per account via tail -15

## Concepts
- himalaya CLI email client
- IMAP trash folder management
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
