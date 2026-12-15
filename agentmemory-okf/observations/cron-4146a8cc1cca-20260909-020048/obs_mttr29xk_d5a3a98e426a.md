---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mttr29xk_d5a3a98e426a
tags: ["IMAP protocol", "CLI email client", "imap_codec", "unsolicited response", "commandrun"]
timestamp: 2026-09-09T07:01:12.758277+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_020048
importance: 2
confidence: 1
---
# Summary

The user listed the available email envelopes using the himalaya CLI. The command returned a table of recent emails along with some IMAP protocol warnings from the client.

## Facts
- Command executed: himalaya envelope list --account default
- The output contains several warning logs related to imap_codec and imap_client regarding missing text and unsolicited status responses
- HIGHESTMODSEQ is 15416530
- The list shows recent email IDs ranging from 112119 to 112129

## Concepts
- IMAP protocol
- CLI email client
- imap_codec
- unsolicited response

## Files
- `.github/workflows/install-e2e.yml`

_Importance: 2 · Confidence: 1_
