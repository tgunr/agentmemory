---
type: CommandRun
title: List Himalaya envelopes
description: Running imap client command to list envelopes for a specific date
resource: agentmemory://observation/obs_mto4itly_eda3ad58b856
tags: ["IMAP", "CLI envelope listing", "imap_codec", "untagged response", "commandrun"]
timestamp: 2026-09-05T08:31:22.720433+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_033016
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes for 2026-08-31 using the himalaya CLI. While the command executed successfully, the resulting table is empty, and the IMAP client logged several warnings regarding response rectification and missing status flags.

## Facts
- Command used: himalaya envelope list --account default date 2026-08-31
- The command returned an empty table header, suggesting no envelopes were found for the specified date
- IMAP client warnings present regarding imap_codec and missing UNSEEN OK untagged responses
- HIGHESTMODSEQ is 15399746

## Concepts
- IMAP
- CLI envelope listing
- imap_codec
- untagged response

_Importance: 3 · Confidence: 1_
