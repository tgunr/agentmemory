---
type: CommandRun
title: List Himalaya Envelopes
description: Checking recent email messages via himalaya CLI
resource: agentmemory://observation/obs_mtuoabvq_8abb39d6827e
tags: ["IMAP", "CLI email client", "himalaya", "envelope listing", "commandrun"]
timestamp: 2026-09-09T22:31:15.867588+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_173011
importance: 2
confidence: 1
---
# Summary

The user queried the local email client (himalaya) to inspect recent envelopes. The output shows a list of recent emails, including a relevant notification about a failed E2E installation run.

## Facts
- Command executed: himalaya envelope list --account default
- IMAP warnings observed regarding missing text and unsolicited responses
- Recent email subjects include CI/CD failures ("[tgunr/hermes-agent] Run failed") and system alerts (Netdata Cloud)
- Highest MODSEQ is 15420871

## Concepts
- IMAP
- CLI email client
- himalaya
- envelope listing

_Importance: 2 · Confidence: 1_
