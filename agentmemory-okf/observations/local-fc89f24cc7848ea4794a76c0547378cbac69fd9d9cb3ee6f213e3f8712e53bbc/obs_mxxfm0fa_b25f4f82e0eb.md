---
type: CommandRun
title: Himalaya envelope listing for default/gmail accounts returned empty results
description: Cron task cron:4146a8cc1cca ran himalaya envelope list for accounts default and gmail on 2026-12-20 and 2026-12-21; all four queries produced no email entries
resource: agentmemory://observation/obs_mxxfm0fa_b25f4f82e0eb
tags: ["Himalaya email CLI", "envelope list command", "cron scheduled task", "mail account configuration", "commandrun"]
timestamp: 2026-12-21T15:30:32.230788+00:00
source: agentmemory
session_id: local-fc89f24cc7848ea4794a76c0547378cbac69fd9d9cb3ee6f213e3f8712e53bbc
importance: 2
confidence: 1
---
# Summary

A scheduled cron job used the Himalaya email CLI to check for new messages across two mail accounts and two days. Despite a successful exit, no envelopes were returned for any account or date, indicating an empty mailbox, unconfigured account, or a date/query mismatch worth investigating before relying on the results.

## Facts
- Command looped over accounts default and gmail and dates 2026-12-20 and 2026-12-21, calling /opt/homebrew/bin/himalaya envelope list --account $acc date $d --page-size 100 with pipe-delimited output formatting
- Tool output contained only the four section headers (=== default 2026-12-20 ===, === default 2026-12-21 ===, === gmail 2026-12-20 ===, === gmail 2026-12-21 ===) with zero email rows for any combination
- Command exited with code 0 and no error message; runtime was 300ms
- Task belongs to cron job 4146a8cc1cca, turn local-fc89f24cc7848ea4794a76c0547378cbac69fd9d9cb3ee6f213e3f8712e53bbc

## Concepts
- Himalaya email CLI
- envelope list command
- cron scheduled task
- mail account configuration

_Importance: 2 · Confidence: 1_
