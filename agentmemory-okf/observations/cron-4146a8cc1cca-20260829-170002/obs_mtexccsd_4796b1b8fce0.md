---
type: CommandRun
title: List Email Envelopes
description: Using himalaya CLI to fetch recent emails
resource: agentmemory://observation/obs_mtexccsd_4796b1b8fce0
tags: ["IMAP protocol", "CLI email client", "himalaya", "CI/CD failure notifications", "commandrun"]
timestamp: 2026-08-29T22:00:28.089075+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_170002
importance: 3
confidence: 1
---
# Summary

The user listed email envelopes for the current date using the himalaya CLI. The output contains several IMAP protocol warnings but successfully displays a table of recent emails, including alerts for failed E2E runs.

## Facts
- Command executed: himalaya envelope list --account default date 2026-08-29
- IMAP client warnings observed regarding missing 'text' fields and untagged HIGHESTMODSEQ responses
- Recent email subjects include CI/CD failures: "[tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)"
- Email IDs range from 111921 to 111928 in the sample output

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- CI/CD failure notifications

_Importance: 3 · Confidence: 1_
