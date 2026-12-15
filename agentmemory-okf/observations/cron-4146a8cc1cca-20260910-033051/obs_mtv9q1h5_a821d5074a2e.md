---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtv9q1h5_a821d5074a2e
tags: ["IMAP", "himalaya cli", "imap_codec", "email envelopes", "commandrun"]
timestamp: 2026-09-10T08:31:20.821629+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_033051
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI. The command returned no envelopes, though several IMAP-related warnings were logged regarding response rectification and missing untagged status responses.

## Facts
- Command used: himalaya envelope list --account default -o json
- The command returned an empty list []
- IMAP warnings detected: missing text in imap_codec and missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15421098

## Concepts
- IMAP
- himalaya cli
- imap_codec
- email envelopes

_Importance: 2 · Confidence: 1_
