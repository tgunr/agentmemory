---
type: CommandRun
title: List email envelopes via Himalaya
description: Querying IMAP account for messages on 2026-09-05
resource: agentmemory://observation/obs_mtou8drx_6135cdb132cf
tags: ["IMAP protocol", "CLI email client", "email envelope", "commandrun"]
timestamp: 2026-09-05T20:31:05.655670+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_153028
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to list email messages for a specific date using the Himalaya CLI. The command successfully returned a table of recent emails despite several IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-05
- Retrieved 7 email envelopes with IDs ranging from 112045 to 112070
- IMAP client warnings noted regarding missing text and unsolicited HIGHESTMODSEQ status

## Concepts
- IMAP protocol
- CLI email client
- email envelope

_Importance: 3 · Confidence: 1_
