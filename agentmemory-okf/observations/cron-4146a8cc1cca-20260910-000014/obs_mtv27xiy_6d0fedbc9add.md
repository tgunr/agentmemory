---
type: CommandRun
title: List Himalaya envelopes
description: Fetching recent email messages via himalaya CLI
resource: agentmemory://observation/obs_mtv27xiy_6d0fedbc9add
tags: ["IMAP protocol", "himalaya CLI", "email envelope", "untagged response", "commandrun"]
timestamp: 2026-09-10T05:01:18.582953+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_000014
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the most recent email envelopes using the himalaya CLI. The output shows a list of emails with IDs, flags, subjects, senders, and dates, while also surfacing some IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default --page-size 30
- IMAP warnings detected regarding missing text and unsolicited untagged responses (HIGHESTMODSEQ)
- Multiple emails identified, including alerts from Netdata Cloud and [tgunr/hermes-agent]

## Concepts
- IMAP protocol
- himalaya CLI
- email envelope
- untagged response

_Importance: 2 · Confidence: 1_
