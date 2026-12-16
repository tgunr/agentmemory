---
type: CommandRun
title: List recent email envelopes
description: Using himalaya CLI to query INBOX
resource: agentmemory://observation/obs_mtoc1hpo_eadeb4242bab
tags: ["email client CLI", "himalaya", "imap envelopes", "commandrun"]
timestamp: 2026-09-05T12:01:51.081280+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_070036
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list the most recent email envelopes from the INBOX using the himalaya tool. This provides a snapshot of recent communications, including financial notifications and support requests.

## Facts
- Command: himalaya envelope list --account default -o json -s 50 -f INBOX
- Retrieved 4 recent emails including transaction summaries and licensing requests
- Email addresses found: davec@polymicro.net, notifications@link.com, advocates@atlassiansupport.atlassian.net, no_reply@am.atlassian.com, Bob@diacom.com

## Concepts
- email client CLI
- himalaya
- imap envelopes

_Importance: 2 · Confidence: 1_
