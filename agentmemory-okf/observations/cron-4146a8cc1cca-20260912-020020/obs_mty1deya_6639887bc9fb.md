---
type: CommandRun
title: List Himalaya email envelopes
description: Executing himalaya envelope list for default account
resource: agentmemory://observation/obs_mty1deya_6639887bc9fb
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-12T07:00:53.358372+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_020020
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI. While the command succeeded, the output contains several IMAP codec warnings and shows no email entries in the resulting table.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-12
- The output includes IMAP protocol warnings regarding missing text and unsolicited status responses
- HIGHESTMODSEQ is 15432163
- The command returned an empty table structure for the specified date

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- imap_codec

_Importance: 3 · Confidence: 1_
