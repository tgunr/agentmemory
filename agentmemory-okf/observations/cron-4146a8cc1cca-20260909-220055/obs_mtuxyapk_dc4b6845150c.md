---
type: CommandRun
title: List Himalaya email envelopes
description: Using himalaya CLI to fetch recent email messages
resource: agentmemory://observation/obs_mtuxyapk_dc4b6845150c
tags: ["IMAP protocol", "email client CLI", "imap_client", "untagged response", "commandrun"]
timestamp: 2026-09-10T03:01:50.645017+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_220055
importance: 2
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes using the himalaya CLI. The command revealed several recent emails and some IMAP protocol warnings regarding untagged responses and missing text fields.

## Facts
- Command used: himalaya envelope list --account default
- The output contains a table of recent emails with ID, FLAGS, SUBJECT, FROM, and DATE
- IMAP client warnings observed: imap_codec missing text, unsolicited HIGHESTMODSEQ, and missing UNSEEN OK untagged response
- Recent email subject: "[tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)"

## Concepts
- IMAP protocol
- email client CLI
- imap_client
- untagged response

_Importance: 2 · Confidence: 1_
