---
type: CommandRun
title: Himalaya mail search queries failed with syntax error
description: Cron task tried to find Sanoid/Syncoid Monitoring emails and root-sent mail with himalaya.
resource: agentmemory://observation/obs_mxxgomyc_6428300e3164
tags: ["himalaya CLI", "email search query syntax", "terminal command debugging", "commandrun"]
timestamp: 2026-12-21T16:00:34.356250+00:00
source: agentmemory
session_id: local-9250d177350fba69538aafe0531d3d5332494c21c4c660adf12a29a930c3ee47
importance: 3
confidence: 1
---
# Summary

The command attempted to search the default Himalaya mail account for monitoring-related and root-sent messages. Both search invocations failed due to CLI query syntax parsing, so no messages were returned. This matters because any follow-up email lookup needs the correct himalaya filter syntax.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope search --account default for subject "Sanoid/Syncoid Monitoring".
- Also ran /opt/homebrew/bin/himalaya envelope search --account default with query "from root".
- Both himalaya commands returned "Error: Error: cannot parse search emails query" because the query syntax was not accepted as shown.
- Parser expected one of not, date, after, from, to, subject, body, flag, or a nested filter, and pointed at the initial '-' in --query.
- The shell command still exited with code 0 and printed the errors before === separators, so success status did not indicate valid search results.

## Concepts
- himalaya CLI
- email search query syntax
- terminal command debugging

_Importance: 3 · Confidence: 1_
