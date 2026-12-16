---
type: discovery
title: Himalaya CLI envelope list help documentation
description: Exploring CLI arguments for listing and filtering email envelopes
resource: agentmemory://observation/obs_mtpo90km_7da56a17b70f
tags: ["CLI filtering", "email envelope", "himalaya CLI", "query syntax", "discovery"]
timestamp: 2026-09-06T10:31:23.681349+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_053030
importance: 3
confidence: 1
---
# Summary

The user ran the help command for `himalaya envelope list` to understand the syntax for filtering and sorting email envelopes. This provides the necessary pattern for programmatic email querying via the CLI.

## Facts
- Command: `himalaya envelope list`
- Supports filter queries using operators: `not`, `and`, `or`
- Supports 8 filter conditions: `date`, `before`, `after`, `from`, `to`, `subject`, `body`, `flag`
- Supports sorting via `order by` with kinds (`date`, `from`, `to`, `subject`) and orders (`asc`, `desc`)
- Key options: `--folder` (default INBOX), `--page`, `--page-size`, `--account`, `--config`

## Concepts
- CLI filtering
- email envelope
- himalaya CLI
- query syntax

_Importance: 3 · Confidence: 1_
