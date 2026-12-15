---
type: CommandRun
title: List email envelopes via himalaya
description: Running himalaya envelope list command
resource: agentmemory://observation/obs_mtv4cdt5_46d098ef5040
tags: ["IMAP protocol", "CLI email client", "imap_codec", "envelope list", "commandrun"]
timestamp: 2026-09-10T06:00:45.527334+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_010025
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the most recent email envelopes using the himalaya CLI. The output shows a table of recent emails but also reveals several IMAP protocol warnings during the fetch process.

## Facts
- Command used: himalaya envelope list --account default -s 50
- Output includes several warning logs from imap_codec and imap_client regarding missing text and unsolicited responses
- Email list includes subjects related to E2E failures, Netdata Cloud monitoring, and various newsletters
- Highest MODSEQ identified as 15421002

## Concepts
- IMAP protocol
- CLI email client
- imap_codec
- envelope list

## Files
- `himalaya`

_Importance: 2 · Confidence: 1_
