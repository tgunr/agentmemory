---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtxuyviw_d8c95520e4af
tags: ["IMAP protocol", "imap_codec", "email envelopes", "himalaya CLI", "commandrun"]
timestamp: 2026-09-12T04:01:37.289543+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_230052
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI. While the command executed successfully, it returned no envelopes and produced several IMAP protocol warnings regarding missing response fields.

## Facts
- Command executed: himalaya envelope list --account default -o json
- Output returned an empty list: []
- Log warnings indicate IMAP codec issues: missing 'text' and missing UNSEEN OK untagged response
- IMAP HIGHESTMODSEQ is 15432163

## Concepts
- IMAP protocol
- imap_codec
- email envelopes
- himalaya CLI

_Importance: 3 · Confidence: 1_
