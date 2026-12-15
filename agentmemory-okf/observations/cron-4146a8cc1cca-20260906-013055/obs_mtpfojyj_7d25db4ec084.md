---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtpfojyj_7d25db4ec084
tags: ["IMAP protocol", "himalaya CLI", "email envelope", "imap_codec", "commandrun"]
timestamp: 2026-09-06T06:31:32.099005+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_013055
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes from the default account created after 2026-09-05. No envelopes were found matching the criteria, although the CLI reported several IMAP-related warnings during the connection.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-05
- The output returned an empty table structure with no email entries found
- IMAP warnings encountered regarding missing text in imap_codec and unsolicited HIGHESTMODSEQ status

## Concepts
- IMAP protocol
- himalaya CLI
- email envelope
- imap_codec

_Importance: 2 · Confidence: 1_
