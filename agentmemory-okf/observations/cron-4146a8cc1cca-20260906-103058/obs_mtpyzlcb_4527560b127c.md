---
type: CommandRun
title: himalaya envelope list query parse error
description: Email search syntax rejected by himalaya query parser
resource: agentmemory://observation/obs_mtpyzlcb_4527560b127c
tags: ["himalaya CLI", "email search query syntax", "command-line flag ordering", "query parser error", "commandrun"]
timestamp: 2026-09-06T15:31:59.812017+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_103058
importance: 3
confidence: 1
---
# Summary

An attempt to list recent INBOX envelopes with himalaya failed because the search query grammar rejected the trailing `date desc -s 50` tokens. The parser only accepts sorters separated by spaces and errored on the `-` from the `-s` size flag, indicating flags must not appear inside/after the query expression. The command should be reissued with the limit flag positioned before the query and with a supported sorter syntax.

## Facts
- Command run: himalaya envelope list --account default --folder INBOX after 2026-09-03 order by date desc -s 50
- Failed with: Error: cannot parse search emails query `date desc -s 50`
- Parser expected a space between sorters (`date`, `from`, `to`, or `subject`) but found `-`
- Exit code reported as 0 despite the error message
- Likely cause: the `-s 50` limit flag and/or `order by ... desc` clause were passed after the query expression and absorbed into the search query

## Concepts
- himalaya CLI
- email search query syntax
- command-line flag ordering
- query parser error

_Importance: 3 · Confidence: 1_
