---
type: CommandRun
title: List Himalaya envelopes
description: Querying email account for recent messages
resource: agentmemory://observation/obs_mtyfamut_517fa91a2753
tags: ["IMAP protocol", "himalaya cli", "email envelope", "imap_codec", "commandrun"]
timestamp: 2026-09-12T13:30:38.253100+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_083019
importance: 3
confidence: 1
---
# Summary

The user attempted to list recent email envelopes using the himalaya CLI. While the command succeeded, the logs show several IMAP protocol warnings related to response rectification and unsolicited status updates.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-12
- IMAP warnings detected regarding missing text in response and unsolicited HIGHESTMODSEQ status
- The command output includes a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- himalaya cli
- email envelope
- imap_codec

_Importance: 3 · Confidence: 1_
