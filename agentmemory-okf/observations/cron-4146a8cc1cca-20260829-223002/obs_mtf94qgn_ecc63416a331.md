---
type: CommandRun
title: Explore himalaya envelope list command
description: Discovering command-line interface for envelope filtering and sorting
resource: agentmemory://observation/obs_mtf94qgn_ecc63416a331
tags: ["CLI filtering", "query syntax", "himalaya envelope", "command line sorting", "commandrun"]
timestamp: 2026-08-30T03:30:27.955945+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_223002
importance: 3
confidence: 1
---
# Summary

The agent ran the help command for `himalaya envelope list` to understand how to query and sort email envelopes. This reveals the syntax for complex filtering and multi-level sorting via the CLI.

## Facts
- Command: `himalaya envelope list [OPTIONS] [QUERY]...`
- Filter operators: `not`, `and`, `or`
- Filter conditions: `date`, `before`, `after`, `from`, `to`, `subject`, `body`, `flag`
- Sort syntax: `order by [kind] [order]` (kinds: `date`, `from`, `to`, `subject`; orders: `asc`, `desc`)
- Option `-f, --folder <NAME>` allows specifying a folder

## Concepts
- CLI filtering
- query syntax
- himalaya envelope
- command line sorting

_Importance: 3 · Confidence: 1_
