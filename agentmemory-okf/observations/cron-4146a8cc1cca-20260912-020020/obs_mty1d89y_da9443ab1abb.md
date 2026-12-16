---
type: CommandRun
title: List Himalaya envelopes
description: Running imap client command to list envelopes for 2026-09-12
resource: agentmemory://observation/obs_mty1d89y_da9443ab1abb
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "envelope listing", "commandrun"]
timestamp: 2026-09-12T07:00:44.704835+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_020020
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the Himalaya CLI. While the command returned successfully, the output contains several IMAP protocol warnings and an empty table structure.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-12
- IMAP warnings detected regarding missing text rectification and unsolicited HIGHESTMODSEQ status
- The output shows the start of a markdown table for envelope data but contains no actual rows

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- envelope listing

_Importance: 2 · Confidence: 1_
