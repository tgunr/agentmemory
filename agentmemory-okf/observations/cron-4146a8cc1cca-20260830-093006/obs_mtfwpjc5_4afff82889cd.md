---
type: CommandRun
title: List email envelopes via himalaya
description: Polling himalaya CLI for recent messages
resource: agentmemory://observation/obs_mtfwpjc5_4afff82889cd
tags: ["IMAP protocol", "CLI polling", "email envelopes", "imap_client", "commandrun"]
timestamp: 2026-08-30T14:30:29.666485+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260830_093006
importance: 3
confidence: 1
---
# Summary

The user executed a shell loop to poll the himalaya CLI for new email envelopes. The output reveals recent email headers and several IMAP protocol warnings from the imap_client and imap_codec modules.

## Facts
- Command used: himalaya envelope list --account default date 2026-08-30
- Found 4 recent emails including a CI failure notification: "[tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)"
- IMAP client logs show warnings regarding missing text rectification and unsolicited HIGHESTMODSEQ responses

## Concepts
- IMAP protocol
- CLI polling
- email envelopes
- imap_client

_Importance: 3 · Confidence: 1_
