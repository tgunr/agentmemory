---
type: CommandRun
title: List Himalaya envelopes and INBOX contents
description: Attempting to inspect email messages via himalaya CLI
resource: agentmemory://observation/obs_mtuwvfhg_d3d9792f3822
tags: ["IMAP", "CLI syntax error", "himalaya email client", "email envelope", "commandrun"]
timestamp: 2026-09-10T02:31:37.243992+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_213050
importance: 3
confidence: 1
---
# Summary

The user attempted to list emails for a specific date and then list all emails in the INBOX using the himalaya CLI. The INBOX query failed because the command-line syntax for filtering by folder was incorrect according to the parser.

## Facts
- Command `himalaya envelope list --account default folder INBOX` failed due to a syntax error.
- The error indicates `folder INBOX` is not a valid query format; it expects `from` or `flag` keywords.
- IMAP logs show a `HIGHESTMODSEQ` of 15420971 and some warnings regarding missing text/UNSEEN responses.

## Concepts
- IMAP
- CLI syntax error
- himalaya email client
- email envelope

_Importance: 3 · Confidence: 1_
