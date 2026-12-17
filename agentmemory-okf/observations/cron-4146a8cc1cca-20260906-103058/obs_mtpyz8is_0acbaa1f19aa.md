---
type: CommandRun
title: Explore himalaya envelope list CLI
description: Checking documentation for himalaya envelope listing command
resource: agentmemory://observation/obs_mtpyz8is_0acbaa1f19aa
tags: ["CLI query language", "envelope filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-09-06T15:31:43.194891+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_103058
importance: 3
confidence: 1
---
# Summary

The user executed the help command for `himalaya envelope list` to understand how to query, filter, and sort email envelopes. This provides the syntax for advanced email searching using the himalaya CLI tool.

## Facts
- Command: `himalaya envelope list [OPTIONS] [QUERY]...`
- Supports filter operators: `not`, `and`, `or`
- Supports 8 filter conditions: `date`, `before`, `after`, `from`, `to`, `subject`, `body`, `flag`
- Supports sorting via `order by` with kinds (date, from, to, subject) and orders (asc, desc)
- Options include `--folder` (default: INBOX), `--page`, `--page-size`, and `--account`

## Concepts
- CLI query language
- envelope filtering
- himalaya CLI

_Importance: 3 · Confidence: 1_
