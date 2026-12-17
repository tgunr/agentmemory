---
type: CommandRun
title: List Himalaya envelopes
description: Checking email inbox contents via himalaya CLI
resource: agentmemory://observation/obs_mtuwwh2e_78894c814b30
tags: ["IMAP", "CLI email client", "himalaya", "envelope list", "commandrun"]
timestamp: 2026-09-10T02:32:25.935100+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_213050
importance: 2
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes using the himalaya CLI. This provides visibility into recent communications, including a notification about a failed E2E test run.

## Facts
- Command used: himalaya envelope list --account default -p 1 -s 3
- The last 10 lines of output show three recent emails
- Recent subjects include: "The Daily Ground Sep 9th", "[tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)", and "You don't hold the key to your own files"
- IMAP warnings observed regarding missing text rectification and unsolicited HIGHESTMODSEQ responses

## Concepts
- IMAP
- CLI email client
- himalaya
- envelope list

_Importance: 2 · Confidence: 1_
