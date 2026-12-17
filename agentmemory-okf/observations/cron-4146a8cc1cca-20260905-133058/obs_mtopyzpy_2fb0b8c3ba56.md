---
type: CommandRun
title: List email envelopes via Himalaya
description: Querying IMAP account for recent messages
resource: agentmemory://observation/obs_mtopyzpy_2fb0b8c3ba56
tags: ["IMAP protocol", "email envelopes", "CLI email client", "himalaya", "commandrun"]
timestamp: 2026-09-05T18:31:49.065595+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_133058
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the Himalaya CLI. The output shows several recent emails and some IMAP protocol warnings during the connection/selection process.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-05
- Retrieved 7 recent email messages from 2026-09-05
- IMAP warnings observed regarding imap_codec and missing UNSEEN OK responses
- HIGHESTMODSEQ reported as 15404373

## Concepts
- IMAP protocol
- email envelopes
- CLI email client
- himalaya

_Importance: 2 · Confidence: 1_
