---
type: CommandRun
title: List Himalaya envelopes
description: Running imap-based envelope list command
resource: agentmemory://observation/obs_mtrmz668_6ce6d0c1de97
tags: ["IMAP", "email envelopes", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-07T19:31:17.113307+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_143028
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes for the default account since 2026-09-07. The command executed successfully but yielded no results, and the IMAP client reported several untagged response warnings.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-07
- The command returned an empty table header with no envelope entries
- IMAP warnings were present regarding missing text in codec and unsolicited HIGHESTMODSEQ response

## Concepts
- IMAP
- email envelopes
- imap_codec
- HIGHESTMODSEQ

_Importance: 3 · Confidence: 1_
