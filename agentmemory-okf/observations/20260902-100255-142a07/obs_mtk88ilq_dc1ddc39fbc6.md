---
type: CommandRun
title: himalaya envelope list returned empty mailbox
description: IMAP warnings but command exited 0; no emails listed
resource: agentmemory://observation/obs_mtk88ilq_dc1ddc39fbc6
tags: ["himalaya CLI", "IMAP envelope listing", "commandrun"]
timestamp: 2026-09-02T15:04:15.658680+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 2
confidence: 1
---
# Summary

The himalaya envelope list command for the default account completed with exit code 0 but returned no emails, only the table header. Several IMAP protocol warnings were emitted but did not cause failure.

## Facts
- Command: himalaya envelope list --account default body printhead
- Exit code: 0
- Output table header present but no email rows
- IMAP warnings: rectified missing text, unsolicited HIGHESTMODSEQ status, missing required UNSEEN OK untagged response

## Concepts
- himalaya CLI
- IMAP envelope listing

_Importance: 2 · Confidence: 1_
