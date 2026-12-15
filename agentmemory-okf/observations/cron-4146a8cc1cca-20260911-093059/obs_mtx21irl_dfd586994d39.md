---
type: CommandRun
title: List Himalaya envelopes
description: Polling imap envelopes using himalaya CLI
resource: agentmemory://observation/obs_mtx21irl_dfd586994d39
tags: ["IMAP protocol", "himalaya CLI", "untagged response", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-11T14:31:51.866937+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_093059
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes via the Himalaya CLI to check for recent messages. While the command runs successfully, it returns no results and triggers several IMAP protocol warnings related to untagged responses and missing text fields.

## Facts
- Command `himalaya envelope list --account default -- after 2026-09-10` was executed in a loop 3 times.
- The output shows an empty table for envelope listings despite multiple attempts.
- IMAP warnings detected: `imap_codec::response` rectification, unsolicited `HIGHESTMODSEQ` status, and missing `UNSEEN OK` untagged response.
- The `HIGHESTMODSEQ` value is 15428937.

## Concepts
- IMAP protocol
- himalaya CLI
- untagged response
- HIGHESTMODSEQ

_Importance: 3 · Confidence: 1_
