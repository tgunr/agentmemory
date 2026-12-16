---
type: CommandRun
title: List Himalaya mail envelopes
description: Executing imap command via himalaya CLI
resource: agentmemory://observation/obs_mtomqhp8_1c2c8d89c257
tags: ["IMAP protocol", "himalaya CLI", "imap_client", "envelope list", "commandrun"]
timestamp: 2026-09-05T17:01:13.625358+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_120039
importance: 2
confidence: 1
---
# Summary

The user attempted to list mail envelopes for a specific date using the himalaya CLI. While the command executed successfully (exit code 0), the IMAP client reported several warnings regarding protocol responses, and no envelopes were found for the specified date.

## Facts
- Command: himalaya envelope list --account default date 2026-09-06
- IMAP warnings detected: imap_codec missing text, unsolicited HIGHESTMODSEQ, and missing UNSEEN OK response
- The command returned an empty table for the requested date

## Concepts
- IMAP protocol
- himalaya CLI
- imap_client
- envelope list

_Importance: 2 · Confidence: 1_
