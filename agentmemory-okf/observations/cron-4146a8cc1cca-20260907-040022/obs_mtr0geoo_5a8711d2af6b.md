---
type: CommandRun
title: List email envelopes via Himalaya CLI
description: Querying imap account for recent messages
resource: agentmemory://observation/obs_mtr0geoo_5a8711d2af6b
tags: ["IMAP protocol", "CLI email client", "himalaya", "envelope list", "JSON output", "commandrun"]
timestamp: 2026-09-07T09:00:50.130147+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_040022
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to list email envelopes using the Himalaya CLI tool. The output contains both IMAP protocol warnings from the client and a JSON array of recent email metadata.

## Facts
- Command used: himalaya envelope list --account default --output json
- The command output includes IMAP protocol warnings regarding missing text and unsolicited HIGHESTMODSEQ responses
- Retrieved 10 recent email objects with IDs ranging from 112081 to 112095
- Email subjects include GitHub notifications, Quora suggestions, and security alerts

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- envelope list
- JSON output

## Files
- `none`

_Importance: 3 · Confidence: 1_
