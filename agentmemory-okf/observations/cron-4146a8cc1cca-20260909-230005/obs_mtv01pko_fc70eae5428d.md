---
type: CommandRun
title: List Himalaya email envelopes
description: Querying email envelopes for account default on 2026-09-10
resource: agentmemory://observation/obs_mtv01pko_fc70eae5428d
tags: ["IMAP protocol", "email envelope", "himalaya cli", "imap_codec", "untagged response", "commandrun"]
timestamp: 2026-09-10T04:00:29.109167+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_230005
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes using the Himalaya CLI. The command returned several IMAP protocol warnings but successfully reached the table header, indicating the command is functional despite codec and status warnings.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-10
- IMAP warnings detected regarding missing text rectification and unsolicited status (HIGHESTMODSEQ 15421002)
- IMAP client reported missing required UNSEEN OK untagged response
- The command output shows the header for an envelope table (ID, FLAGS, SUBJECT, FROM, DATE)

## Concepts
- IMAP protocol
- email envelope
- himalaya cli
- imap_codec
- untagged response

_Importance: 3 · Confidence: 1_
