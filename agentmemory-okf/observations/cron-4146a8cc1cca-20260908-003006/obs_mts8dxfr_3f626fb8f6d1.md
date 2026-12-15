---
type: CommandRun
title: Himalaya CLI: envelope list help
description: Exploring command syntax for listing and filtering email envelopes
resource: agentmemory://observation/obs_mts8dxfr_3f626fb8f6d1
tags: ["CLI filtering", "query syntax", "email envelope management", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T05:30:37.572410+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_003006
importance: 2
confidence: 1
---
# Summary

The user ran the help command for `himalaya envelope list` to understand how to query, filter, and sort email envelopes. This provides the necessary syntax for advanced searching within the Himalaya CLI tool.

## Facts
- Command: `himalaya envelope list [OPTIONS] [QUERY]...`
- Supports complex filter queries using operators: `not`, `and`, `or`
- Filter conditions: `date`, `before`, `after`, `from`, `to`, `subject`, `body`, `flag`
- Supports sorting via `order by` with kinds (`date`, `from`, `to`, `subject`) and orders (`asc`, `desc`)
- Key options include `--folder`, `--page`, `--page-size`, `--account`, and `--config`

## Concepts
- CLI filtering
- query syntax
- email envelope management
- himalaya CLI

_Importance: 2 · Confidence: 1_
