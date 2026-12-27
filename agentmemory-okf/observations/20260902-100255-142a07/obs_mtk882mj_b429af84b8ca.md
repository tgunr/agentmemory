---
type: CommandRun
title: Search emails by subject "eufy" returned no results
description: himalaya envelope list --account default subject eufy
resource: agentmemory://observation/obs_mtk882mj_b429af84b8ca
tags: ["email search", "himalaya CLI", "IMAP envelope listing", "commandrun"]
timestamp: 2026-09-02T15:03:54.950552+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 2
confidence: 1
---
# Summary

Ran himalaya to list envelopes filtered by subject "eufy" on the default account. The command completed successfully but returned zero matching emails; only the table header was printed. IMAP protocol warnings appeared but did not affect execution.

## Facts
- Command: himalaya envelope list --account default subject eufy
- Exit code: 0
- Result table has header only (ID, FLAGS, SUBJECT, FROM, DATE) with no matching rows
- IMAP warnings present but non-fatal (HIGHESTMODSEQ, missing UNSEEN response)

## Concepts
- email search
- himalaya CLI
- IMAP envelope listing

_Importance: 2 · Confidence: 1_
