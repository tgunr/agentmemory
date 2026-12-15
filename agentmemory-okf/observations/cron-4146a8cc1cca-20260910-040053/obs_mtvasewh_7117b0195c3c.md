---
type: CommandRun
title: List Himalaya mail envelopes
description: Executing imap command to list envelopes for 2026-09-10
resource: agentmemory://observation/obs_mtvasewh_7117b0195c3c
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "envelope list", "commandrun"]
timestamp: 2026-09-10T09:01:11.147867+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_040053
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI. The command produced several IMAP-related warnings from the codec and client task resolver, though it successfully returned the table structure for the mail list.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-10
- IMAP warnings present regarding missing text rectification and unsolicited HIGHESTMODSEQ response
- IMAP client reported missing required UNSEEN OK untagged response
- The command output provides a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- envelope list

_Importance: 3 · Confidence: 1_
