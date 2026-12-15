---
type: CommandRun
title: List Himalaya envelopes
description: Retrieving email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtp98hyq_171d74c0fb8c
tags: ["IMAP protocol", "himalaya CLI", "email envelope", "imap_codec", "commandrun"]
timestamp: 2026-09-06T03:31:05.321705+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_223029
importance: 3
confidence: 1
---
# Summary

The user attempted to list recent email envelopes using the himalaya CLI. While the command executed successfully, it returned several IMAP protocol warnings and no actual email data in the table.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-05
- IMAP warnings observed regarding missing text in codec and unsolicited HIGHESTMODSEQ response
- The command output shows an empty table structure with no email entries listed

## Concepts
- IMAP protocol
- himalaya CLI
- email envelope
- imap_codec

_Importance: 3 · Confidence: 1_
