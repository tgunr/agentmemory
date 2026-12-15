---
type: CommandRun
title: List Himalaya IMAP envelopes
description: Querying email envelopes for 2026-09-13
resource: agentmemory://observation/obs_mtz506oq_7c9f8a34bf7b
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-13T01:30:20.757605+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_203000
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI. The command returned several IMAP protocol warnings but successfully initialized the table header for the results.

## Facts
- Command executed: himalaya envelope list --account default --page-size 50 date 2026-09-13
- IMAP warnings detected regarding missing text in imap_codec and missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15435567
- The command output contains a header for an ID/FLAGS/SUBJECT/FROM/DATE table but no data rows in the first 80 lines

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
