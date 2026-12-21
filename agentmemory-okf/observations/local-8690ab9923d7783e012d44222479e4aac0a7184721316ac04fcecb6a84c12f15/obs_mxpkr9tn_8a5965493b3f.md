---
type: Error
title: himalaya envelope search fails on quoted multi-word filter
description: Cron task email search query rejected by himalaya parser (exit 1)
resource: agentmemory://observation/obs_mxpkr9tn_8a5965493b3f
tags: ["himalaya CLI", "email search query syntax", "Gmail search", "cron task", "CLI parse error", "error"]
timestamp: 2026-12-16T03:32:26.363281+00:00
source: agentmemory
session_id: local-8690ab9923d7783e012d44222479e4aac0a7184721316ac04fcecb6a84c12f15
importance: 4
confidence: 1
---
# Summary

The himalaya CLI email search for urgent/action-required messages failed with a query parse error at the quoted multi-word body/subject value 'action required'. The parser expects filters separated by spaces or boolean operators and does not support quoted phrases, so the cron job's search must be rewritten using single-word filters or by splitting into separate queries.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail --json "after 2026-12-13 and (body urgent or subject urgent or body 'action required' or subject 'action required' or body 'reply today' or subject 'reply today')"
- Error: cannot parse search emails query; parser reported at query:1:69 "found 'r' expected space between filters, `and`, `or`, or nested filter closing ')'"
- Failure occurs inside the single-quoted multi-word value 'action required' (position 69), indicating himalaya search filters do not accept quoted phrases containing spaces
- Exit code 1; duration 485ms; run under cron task_id cron:4146a8cc1cca:42eaa1c9a21046b4b4c9c1941923ea42
- Account used: gmail; output format --json; sources and backtrace empty

## Concepts
- himalaya CLI
- email search query syntax
- Gmail search
- cron task
- CLI parse error

_Importance: 4 · Confidence: 1_
