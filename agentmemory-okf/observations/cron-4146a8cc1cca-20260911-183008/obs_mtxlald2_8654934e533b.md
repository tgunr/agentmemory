---
type: CommandRun
title: List Himalaya envelopes
description: Querying imap account for recent envelopes
resource: agentmemory://observation/obs_mtxlald2_8654934e533b
tags: ["IMAP protocol", "himalaya CLI", "envelope management", "imap_codec", "commandrun"]
timestamp: 2026-09-11T23:30:47.835906+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_183008
importance: 2
confidence: 1
---
# Summary

The user attempted to list recent envelopes using the himalaya CLI. The command executed successfully but returned IMAP warnings and an empty list, suggesting no envelopes matched the criteria or there are protocol-level warnings in the IMAP client.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-11
- Output contains IMAP protocol warnings regarding missing text and unsolicited responses
- HIGHESTMODSEQ is 15432066
- The command returned an empty table structure for the envelope list

## Concepts
- IMAP protocol
- himalaya CLI
- envelope management
- imap_codec

## Files
- `none`

_Importance: 2 · Confidence: 1_
