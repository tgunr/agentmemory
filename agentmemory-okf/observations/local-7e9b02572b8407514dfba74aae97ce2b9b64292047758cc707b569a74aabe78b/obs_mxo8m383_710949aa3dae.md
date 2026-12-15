---
type: CommandRun
title: Check himalaya envelope search help
description: Exploring CLI syntax for the himalaya email client
resource: agentmemory://observation/obs_mxo8m383_710949aa3dae
tags: ["CLI help documentation", "Query DSL", "Email envelope search", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T05:04:42.963833+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 3
confidence: 1
---
# Summary

The user executed a help command for `himalaya envelope search` to understand the query syntax and available CLI arguments. This provides the necessary documentation to construct complex email searches using the himalaya tool.

## Facts
- The command `himalaya envelope search` uses a shared query DSL for searching envelopes.
- Query conditions include `date`, `after`, `from`, `to`, `subject`, `body`, and `flag`.
- Supports boolean operators `and`, `or`, `not` and grouping with parentheses.
- Sorting is supported via `order by <date|from|to|subject> [asc|desc]`.
- Options include `--mailbox`, `--page`, `--page-size`, `--account`, and `--backend` (auto, imap, jmap, gmail, etc.).
- Can output results in JSON format using the `--json` flag.

## Concepts
- CLI help documentation
- Query DSL
- Email envelope search
- himalaya CLI

_Importance: 3 · Confidence: 1_
