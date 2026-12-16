---
type: CommandRun
title: List email envelopes via Himalaya
description: Querying imap envelopes for the default account since 2026-09-05
resource: agentmemory://observation/obs_mtp3vhbi_64552feb2ee3
tags: ["IMAP", "email envelope", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-06T01:00:59.878901+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_200008
importance: 3
confidence: 1
---
# Summary

The user attempted to list recent email envelopes using the Himalaya CLI tool. While the command executed successfully, the IMAP server returned warnings regarding missing text fields and untagged responses, and no emails were found for the specified period.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-05
- IMAP client reported several warnings regarding imap_codec and imap_client tasks
- HIGHESTMODSEQ is 15404754
- The command returned an empty table header, indicating no envelopes matched the criteria

## Concepts
- IMAP
- email envelope
- himalaya CLI
- imap_codec

_Importance: 3 · Confidence: 1_
