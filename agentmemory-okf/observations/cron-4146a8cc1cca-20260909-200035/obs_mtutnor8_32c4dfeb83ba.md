---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtutnor8_32c4dfeb83ba
tags: ["IMAP protocol", "email envelopes", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-10T01:01:37.162366+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_200035
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes from the default account created after 2026-09-09. While the command ran successfully, the output shows several IMAP protocol warnings and no actual envelope entries.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-09
- IMAP warnings detected: missing text in imap_codec and missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15420971
- The command returned an empty table header, indicating no envelopes found matching the criteria

## Concepts
- IMAP protocol
- email envelopes
- himalaya CLI
- imap_codec

_Importance: 2 · Confidence: 1_
