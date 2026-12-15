---
type: CommandRun
title: List email envelopes via himalaya
description: Querying imap account for recent messages
resource: agentmemory://observation/obs_mtupc81q_76fc9f35b2f8
tags: ["IMAP protocol", "email envelope", "CLI", "himalaya", "commandrun"]
timestamp: 2026-09-09T23:00:43.803860+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_180016
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to list recent email envelopes in JSON format using the himalaya CLI. The output contains several notification emails, including a failure alert for the hermes-agent repository, and shows some IMAP protocol warnings during the fetch process.

## Facts
- Command used: himalaya envelope list --account default -o json
- Received 10 email envelopes for the date 2026-09-09
- One email related to [tgunr/hermes-agent] Run failed: Install & Update E2E
- IMAP warnings detected regarding missing text in response and unsolicited HIGHESTMODSEQ status

## Concepts
- IMAP protocol
- email envelope
- CLI
- himalaya

_Importance: 3 · Confidence: 1_
