---
type: CommandRun
title: List Himalaya envelopes
description: Retrieving recent email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mty0bwut_a00273e95c2c
tags: ["IMAP protocol", "email envelopes", "himalaya CLI", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-12T06:31:43.633839+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_013015
importance: 3
confidence: 1
---
# Summary

The user attempted to list the last 20 email envelopes for the default account since 2026-09-12. While the command ran successfully, the output shows several IMAP codec and task resolver warnings, and no actual email data was returned in the table.

## Facts
- Command executed: himalaya envelope list --account default -s 20 after 2026-09-12
- Output contains IMAP warnings regarding missing text and untagged responses
- HIGHESTMODSEQ detected as 15432163
- The command returned an empty table header for email envelopes

## Concepts
- IMAP protocol
- email envelopes
- himalaya CLI
- imap_codec
- HIGHESTMODSEQ

_Importance: 3 · Confidence: 1_
