---
type: CommandRun
title: List Himalaya email envelopes
description: Running himalaya envelope list command
resource: agentmemory://observation/obs_mtuwvls9_25a40e1ba9bd
tags: ["IMAP protocol", "CLI email client", "himalaya", "envelope listing", "commandrun"]
timestamp: 2026-09-10T02:31:45.409953+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_213050
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the most recent email envelopes using the himalaya CLI. The output contains both IMAP protocol warnings and a formatted table of recent email metadata.

## Facts
- Command used: himalaya envelope list --account default -p 1
- IMAP client logs show warnings regarding missing text rectification and unsolicited HIGHESTMODSEQ responses
- Displayed emails include subjects like "[tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)"
- Total recent envelopes listed include IDs ranging from 112142 to 112151

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- envelope listing

_Importance: 2 · Confidence: 1_
