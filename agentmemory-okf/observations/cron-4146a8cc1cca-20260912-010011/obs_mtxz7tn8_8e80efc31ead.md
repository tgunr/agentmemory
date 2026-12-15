---
type: CommandRun
title: List Himalaya envelopes
description: Querying mail envelopes for the current date
resource: agentmemory://observation/obs_mtxz7tn8_8e80efc31ead
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "untagged response", "commandrun"]
timestamp: 2026-09-12T06:00:33.226476+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_010011
importance: 3
confidence: 1
---
# Summary

The user attempted to list mail envelopes for the specific date using the himalaya CLI. While the command exited successfully, the logs indicate several IMAP protocol warnings and an empty results table.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-12
- IMAP warnings detected regarding missing text rectification and unsolicited HIGHESTMODSEQ status
- IMAP client reported a missing required UNSEEN OK untagged response
- The command output returned an empty table header, suggesting no envelopes matched the criteria or the listing failed to populate

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- untagged response

_Importance: 3 · Confidence: 1_
