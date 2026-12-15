---
type: CommandRun
title: List Himalaya envelopes
description: Fetching recent email messages using himalaya CLI
resource: agentmemory://observation/obs_mtz630f3_af1dc5a36573
tags: ["email client", "IMAP protocol", "CLI", "himalaya", "commandrun"]
timestamp: 2026-09-13T02:00:32.218252+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_210005
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list the most recent 50 email envelopes using the Himalaya client. The output provides a tabular view of message IDs, flags, subjects, senders, and dates, while also revealing some IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default -s 50
- The command output includes several warnings related to imap_codec and imap_client tasks
- Recent emails include notifications from Netdata Cloud, OpenAI, Suno, and PayPal
- Email IDs range from 112187 to 112212 in the visible output

## Concepts
- email client
- IMAP protocol
- CLI
- himalaya

## Files
- `none`

_Importance: 2 · Confidence: 1_
