---
type: CommandRun
title: List Himalaya envelopes
description: Running imap-based envelope listing command
resource: agentmemory://observation/obs_mtvaskfy_6b7d79c400ee
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-10T09:01:18.330165+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_040053
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI. The output shows IMAP protocol warnings but results in an empty table header, suggesting either no emails matched the criteria or there is a protocol handling issue.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-10
- IMAP warnings detected regarding missing text in imap_codec and unsolicited HIGHESTMODSEQ status
- The command returned a partially empty table structure with no specific email rows displayed in the tail output

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- imap_codec

_Importance: 2 · Confidence: 1_
