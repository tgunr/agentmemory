---
type: file_edit
title: Update hermes-verify-mdsql.js query logic
description: Replacing schema discovery with a complex SQL join and deduplication logic
resource: agentmemory://observation/obs_mxo97u2g_7e69fa951d97
tags: ["SQL JOIN", "Deduplication", "Apple Epoch offset", "SQLite pragma", "Data verification", "file_edit"]
timestamp: 2026-12-15T05:21:37.528130+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 6
confidence: 1
---
# Summary

The script was updated to perform actual data retrieval and deduplication instead of just inspecting table schema. It now fetches message metadata and implements business logic to handle duplicate entries by prioritizing INBOX locations.

## Facts
- Replaces simple column discovery with a comprehensive SELECT statement joining messages, addresses, subjects, summaries, and mailboxes.
- Implements time-window filtering using a custom Apple epoch offset (978307200).
- Includes a deduplication mechanism that uses a Map to prefer records found in the INBOX mailbox.
- Filters out various junk/system mailboxes (Spam, Deleted, Sent, Drafts, Trash) via SQL NOT LIKE clauses.
- Writes the deduped results to /tmp/hermes-verify-window.json for verification.

## Concepts
- SQL JOIN
- Deduplication
- Apple Epoch offset
- SQLite pragma
- Data verification

## Files
- `/tmp/hermes-verify-mdsql.js`

_Importance: 6 · Confidence: 1_
