---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtepuees_d0df3b48a1e2
tags: ["IMAP protocol", "CLI email client", "himalaya", "email envelope", "commandrun"]
timestamp: 2026-08-29T18:30:33.073621+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_133000
importance: 3
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes using the Himalaya CLI. The output shows a list of emails received since 2026-08-22 and reveals several IMAP protocol warnings during the retrieval process.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope list --account default after 2026-08-22
- Output contains recent email metadata including ID, FLAGS, SUBJECT, FROM, and DATE
- IMAP warnings detected regarding missing text rectification and unsolicited HIGHESTMODSEQ responses
- Recent email subjects include topics on coding tools, medical info, CI/CD failures, and system alerts

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- email envelope

_Importance: 3 · Confidence: 1_
