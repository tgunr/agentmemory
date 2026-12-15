---
type: CommandRun
title: List Himalaya mail envelopes
description: Querying email envelopes for 2026-08-30 via himalaya CLI
resource: agentmemory://observation/obs_mtfvmyx7_9491b6670b4e
tags: ["IMAP protocol", "himalaya cli", "email envelope", "untagged response", "commandrun"]
timestamp: 2026-08-30T14:00:30.279985+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260830_090007
importance: 3
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the himalaya CLI. The output contains several IMAP protocol warnings but successfully displays a table of recent emails, including a relevant failure notification from hermes-agent.

## Facts
- Command used: himalaya envelope list --account default date 2026-08-30
- IMAP client warnings observed regarding missing 'text' and 'UNSEEN OK' untagged responses
- HIGHESTMODSEQ is 15375636
- Recent email ID 111934 subject: "[tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)"

## Concepts
- IMAP protocol
- himalaya cli
- email envelope
- untagged response

_Importance: 3 · Confidence: 1_
