---
type: CommandRun
title: List Himalaya Envelopes
description: Retrieving recent email messages via himalaya CLI
resource: agentmemory://observation/obs_mtuwvu8o_c5f696e1f88c
tags: ["IMAP protocol", "himalaya CLI", "email envelope", "CI/CD failure notification", "commandrun"]
timestamp: 2026-09-10T02:31:56.365522+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_213050
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the latest 5 email envelopes using the himalaya CLI. The output shows several IMAP protocol warnings but successfully displays a table of recent emails, including one relevant to a failed CI/CD run.

## Facts
- Command used: himalaya envelope list --account default -p 1 -s 5
- Retrieved 5 recent messages with IDs ranging from 112147 to 112151
- IMAP warnings detected regarding missing text rectification and unsolicited HIGHESTMODSEQ status
- One email subject indicates a failed E2E install/update run: [tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)

## Concepts
- IMAP protocol
- himalaya CLI
- email envelope
- CI/CD failure notification

## Files
- `none`

_Importance: 2 · Confidence: 1_
