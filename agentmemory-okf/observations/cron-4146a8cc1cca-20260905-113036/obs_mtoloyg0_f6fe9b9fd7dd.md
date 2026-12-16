---
type: CommandRun
title: himalaya envelope list help
description: Exploring CLI syntax for envelope listing
resource: agentmemory://observation/obs_mtoloyg0_f6fe9b9fd7dd
tags: ["CLI query language", "email envelope filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-09-05T16:32:02.387663+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_113036
importance: 3
confidence: 1
---
# Summary

The user queried the help documentation for the `himalaya envelope list` command. This reveals the complex query syntax used for filtering and sorting email envelopes within the himalaya CLI.

## Facts
- Command: `himalaya envelope list [OPTIONS] [QUERY]...`
- Supports filter operators: `not`, `and`, `or`
- Supports 8 conditions: `date`, `before`, `after`, `from`, `to`, `subject`, `body`, `flag`
- Supports sorting via `order by [kind] [order]` (kinds: date, from, to, subject; orders: asc, desc)
- Options include folder selection (`-f`), pagination (`-p`, `-s`), account override (`-a`), and config path (`-c`)

## Concepts
- CLI query language
- email envelope filtering
- himalaya CLI

_Importance: 3 · Confidence: 1_
