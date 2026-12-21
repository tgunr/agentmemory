---
type: CommandRun
title: Himalaya envelope list query failed to parse
description: Attempting to list default-account mail envelopes after a timestamp
resource: agentmemory://observation/obs_mts32t6e_cca63dca904f
tags: ["Himalaya CLI", "email envelope listing", "search query syntax", "date/time filtering", "command error handling", "commandrun"]
timestamp: 2026-09-08T03:02:00.751893+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_220042
importance: 2
confidence: 1
---
# Summary

A terminal command attempted to list default-account email envelopes after a specific timestamp using Himalaya. Himalaya rejected the inline after query with a parsing error, so no envelope listing output was returned. The zero exit code suggests the failure may not have been surfaced by the shell result alone.

## Facts
- The command ran himalaya envelope list --account default after 2026-09-08T02:31:24+00:00 with a 30-second timeout.
- Himalaya returned: Error: cannot parse search emails query `after 2026-09-08T02:31:24+00:00`.
- The parser message said found end of input expected backslash at the end of the query.
- The terminal reported exit_code 0 even though the command produced this error.

## Concepts
- Himalaya CLI
- email envelope listing
- search query syntax
- date/time filtering
- command error handling

_Importance: 2 · Confidence: 1_
