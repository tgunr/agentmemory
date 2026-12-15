---
type: CommandRun
title: List email envelopes via Himalaya
description: Running himalaya envelope list command
resource: agentmemory://observation/obs_mtor0uer_ebf9ffaf65ea
tags: ["IMAP protocol", "CLI email client", "imap_codec", "untagged response", "commandrun"]
timestamp: 2026-09-05T19:01:15.109418+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_140006
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the Himalaya CLI. The output shows a list of recent emails and several IMAP protocol warnings related to response parsing and task resolution.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-05 order by date desc
- Retrieved 7 email envelopes for 2026-09-05
- IMAP warnings observed regarding missing text rectification and missing UNSEEN OK untagged responses
- HIGHESTMODSEQ is 15404373

## Concepts
- IMAP protocol
- CLI email client
- imap_codec
- untagged response

_Importance: 2 · Confidence: 1_
