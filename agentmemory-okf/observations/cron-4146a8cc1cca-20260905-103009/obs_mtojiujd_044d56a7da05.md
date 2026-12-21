---
type: CommandRun
title: List email envelopes via himalaya CLI
description: himalaya envelope list --account default date 2026-09-05
resource: agentmemory://observation/obs_mtojiujd_044d56a7da05
tags: ["himalaya CLI", "IMAP", "email envelope listing", "commandrun"]
timestamp: 2026-09-05T15:31:18.161044+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_103009
importance: 4
confidence: 1
---
# Summary

Ran the himalaya CLI to list email envelopes for account default on 2026-09-05. The command completed successfully and returned five messages, though the IMAP client logged warnings about missing UNSEEN OK untagged responses and rectified missing text fields. The results span homeowner notices, transaction summaries, cloud subscription cancellation, and invoice payment emails.

## Facts
- Command: himalaya envelope list --account default date 2026-09-05
- Exit code: 0; command succeeded
- 5 email envelopes returned for 2026-09-05 (IDs 112068, 112054, 112053, 112049, 112045)
- Email ID 112068 from "Your Northridge neighbors" is flagged with `*`
- IMAP warnings: missing UNSEEN OK untagged response; rectified missing `text` to "..."; unsolicited HIGHESTMODSEQ 15403921 status
- Senders include Atlassian (invoice IN-007-999-407), Quora Digest, Link, cst-dev+cst-support-service-gsac-bot

## Concepts
- himalaya CLI
- IMAP
- email envelope listing

_Importance: 4 · Confidence: 1_
