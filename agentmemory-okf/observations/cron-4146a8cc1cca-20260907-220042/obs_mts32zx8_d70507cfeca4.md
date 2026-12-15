---
type: CommandRun
title: List Himalaya mail envelopes
description: Querying mail envelopes for the current date via terminal
resource: agentmemory://observation/obs_mts32zx8_d70507cfeca4
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "email envelope", "commandrun"]
timestamp: 2026-09-08T03:02:09.498205+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_220042
importance: 3
confidence: 1
---
# Summary

The user attempted to list mail envelopes for 2026-09-08 using the himalaya CLI. The command executed successfully but yielded several IMAP protocol warnings and no actual mail entries in the resulting table.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-08
- IMAP warnings detected: missing text in imap_codec, unsolicited HIGHESTMODSEQ response, and missing UNSEEN OK untagged response
- The command returned an empty table structure for the requested date

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- email envelope

_Importance: 3 · Confidence: 1_
