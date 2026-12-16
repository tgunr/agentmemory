---
type: CommandRun
title: List Himalaya envelopes
description: Querying imap envelopes via himalaya CLI
resource: agentmemory://observation/obs_mttu99rj_0218fa735bd5
tags: ["IMAP protocol", "himalaya cli", "imap_codec", "envelope listing", "commandrun"]
timestamp: 2026-09-09T08:30:37.988665+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_033002
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for the default account using the himalaya CLI. The operation returned no envelopes, accompanied by several IMAP protocol warnings related to untagged responses and missing text fields.

## Facts
- Command executed: himalaya envelope list --account default -o json
- The command returned an empty list: []
- Logs show imap_codec and imap_client warnings regarding missing text and untagged responses
- HIGHESTMODSEQ is 15418017

## Concepts
- IMAP protocol
- himalaya cli
- imap_codec
- envelope listing

_Importance: 2 · Confidence: 1_
