---
type: CommandRun
title: List email envelopes via Himalaya
description: Executing himalaya envelope list command
resource: agentmemory://observation/obs_mtxk7ug8_827d9135abd4
tags: ["IMAP protocol", "CLI email client", "JSON output", "himalaya", "commandrun"]
timestamp: 2026-09-11T23:00:40.035494+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_180003
importance: 3
confidence: 1
---
# Summary

The user listed recent email envelopes using the Himalaya CLI tool. The output contained JSON data representing recent messages and several IMAP protocol warnings during the connection process.

## Facts
- Command used: himalaya envelope list --account default -o json
- Retrieved 4 recent emails including GitHub notifications and Netdata alerts
- IMAP client produced several warnings regarding missing text and unsolicited HIGHESTMODSEQ responses
- Email IDs: 112189 (GitHub run failed), 112188 (Netdata memory warning), 112187 (Suno), 112186 (Netdata memory warning)

## Concepts
- IMAP protocol
- CLI email client
- JSON output
- himalaya

## Files
- `none`

_Importance: 3 · Confidence: 1_
