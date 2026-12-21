---
type: CommandRun
title: Himalaya envelope list date filter failed
description: Attempting to list emails for 2026-09-08 with limit 100
resource: agentmemory://observation/obs_mtspkbre_9ce7fedd040d
tags: ["Himalaya CLI", "email envelope listing", "search query syntax", "commandrun"]
timestamp: 2026-09-08T13:31:29.523457+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_083019
importance: 1
confidence: 1
---
# Summary

The attempted Himalaya mail listing command failed because CLI flags were passed into the search-email query parser instead of being accepted as envelope-list options. This indicates the date and limit need to be supplied in a syntax the tool recognizes before querying mail for that date.

## Facts
- Ran `himalaya envelope list --date 2026-09-08 --limit 100` with a 30-second timeout.
- Himalaya reported: cannot parse search emails query `--date 2026-09-08 --limit 100`.
- The parser expected one of: `not`, `date`, `before`, `after`, `from`, `to`, `subject`, `body`, `flag`, or a nested filter.
- The command exited with code 0 despite returning the parse error.

## Concepts
- Himalaya CLI
- email envelope listing
- search query syntax

_Importance: 1 · Confidence: 1_
