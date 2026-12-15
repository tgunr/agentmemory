---
type: CommandRun
title: Explore himalaya envelope list command help
description: Inspecting CLI syntax for sorting and filtering envelopes
resource: agentmemory://observation/obs_mtd8a9qi_4633bc592ccc
tags: ["CLI argument parsing", "mail client filtering", "himalaya", "commandrun"]
timestamp: 2026-08-28T17:31:14.246803+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_123012
importance: 3
confidence: 1
---
# Summary

The user examined the help output for the 'himalaya envelope list' command to understand its filtering and sorting capabilities. This provides the necessary syntax for interacting with the himalaya mail client via CLI.

## Facts
- himalaya envelope list supports sorting by 'from', 'to', 'subject', and 'kind' (asc/desc)
- Supports compound filtering using 'and' (e.g., subject foo and body bar)
- Supports multi-column sorting (e.g., order by date desc subject)
- Options include --folder (default: INBOX), --page, --page-size, and --account

## Concepts
- CLI argument parsing
- mail client filtering
- himalaya

_Importance: 3 · Confidence: 1_
