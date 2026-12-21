---
type: CommandRun
title: Himalaya envelope listing for 2026-09-06 returned empty table
description: Command ran on the default account and produced only a table header with IMAP warnings
resource: agentmemory://observation/obs_mtpdjlko_b0a451901cb2
tags: ["Himalaya CLI", "IMAP envelope listing", "mailbox date filtering", "commandrun"]
timestamp: 2026-09-06T05:31:41.681139+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_003047
importance: 2
confidence: 1
---
# Summary

A Himalaya command queried the default account's mail envelope for 2026-09-06. IMAP warnings appeared, but the process succeeded and the envelope table contained no entries.

## Facts
- Command: himalaya envelope list --account default 'date 2026-09-06' 2>&1 | tail -40
- Exit code was 0.
- Output included IMAP warnings about a missing rectified text response, HIGHESTMODSEQ 15404988, and a missing required UNSEEN OK untagged response.
- The envelope table had headers ID, FLAGS, SUBJECT, FROM, and DATE but contained no data rows.

## Concepts
- Himalaya CLI
- IMAP envelope listing
- mailbox date filtering

_Importance: 2 · Confidence: 1_
