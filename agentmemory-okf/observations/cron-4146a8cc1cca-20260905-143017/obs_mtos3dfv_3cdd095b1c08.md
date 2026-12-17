---
type: CommandRun
title: List email envelopes via himalaya
description: Querying imap account for recent messages
resource: agentmemory://observation/obs_mtos3dfv_3cdd095b1c08
tags: ["IMAP protocol", "email envelope", "imap_client", "himalaya CLI", "commandrun"]
timestamp: 2026-09-05T19:31:12.708997+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_143017
importance: 2
confidence: 1
---
# Summary

The user listed the email envelopes for the default account on the current date. The output shows a list of recent messages and several IMAP protocol warnings from the imap_client and imap_codec modules.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-05
- Retrieved 7 recent emails with IDs ranging from 112045 to 112070
- IMAP warnings detected regarding missing 'text' in responses and 'HIGHESTMODSEQ' unsolicited statuses

## Concepts
- IMAP protocol
- email envelope
- imap_client
- himalaya CLI

_Importance: 2 · Confidence: 1_
