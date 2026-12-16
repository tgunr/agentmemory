---
type: CommandRun
title: List Himalaya Envelopes
description: Querying IMAP envelopes for the default account
resource: agentmemory://observation/obs_mtuche8o_d52ed1a26216
tags: ["IMAP protocol", "envelope list", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-09T17:00:50.132000+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_120017
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI. The command returned several IMAP protocol warnings (imap_codec and imap_client) and an empty table, suggesting no envelopes matched the criteria or the IMAP synchronization encountered minor protocol discrepancies.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-09
- Output contains IMAP warnings regarding missing text and unsolicited HIGHESTMODSEQ status
- Output includes an empty table structure for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- envelope list
- imap_codec
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
