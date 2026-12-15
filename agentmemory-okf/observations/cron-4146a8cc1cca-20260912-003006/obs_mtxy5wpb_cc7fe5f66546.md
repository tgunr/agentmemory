---
type: CommandRun
title: List Himalaya envelopes
description: Polling imap-based envelope list via command line
resource: agentmemory://observation/obs_mtxy5wpb_cc7fe5f66546
tags: ["IMAP protocol", "envelope listing", "imap_codec", "unsolicited response", "commandrun"]
timestamp: 2026-09-12T05:31:04.262879+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_003006
importance: 3
confidence: 1
---
# Summary

The user executed a retry loop to poll for the availability of envelopes in the Himalaya system. The command succeeded in retrieving the envelope table structure despite several IMAP protocol warnings in the logs.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-12
- The output contains IMAP protocol warnings regarding missing text and unsolicited status responses
- The command successfully found an envelope list header: | ID | FLAGS | SUBJECT | FROM | DATE |
- IMAP HIGHESTMODSEQ is 15432163

## Concepts
- IMAP protocol
- envelope listing
- imap_codec
- unsolicited response

_Importance: 3 · Confidence: 1_
