---
type: CommandRun
title: List email envelopes via Himalaya
description: Querying IMAP envelopes for 2026-09-09
resource: agentmemory://observation/obs_mtugs2mk_0a5ab37f73bb
tags: ["IMAP protocol", "himalaya client", "email envelope", "JSON output", "commandrun"]
timestamp: 2026-09-09T19:01:06.757292+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_140037
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to list email envelopes using the Himalaya client. The command returned a JSON array of recent emails along with some IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default -o json
- Returned 11 email envelopes for the date 2026-09-09
- IMAP warnings present regarding missing 'text' in response and unsolicited HIGHESTMODSEQ status
- Notable emails include Netdata Cloud alerts and Basic Memory newsletter

## Concepts
- IMAP protocol
- himalaya client
- email envelope
- JSON output

## Files
- `none`

_Importance: 3 · Confidence: 1_
