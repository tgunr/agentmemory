---
type: CommandRun
title: Himalaya email search syntax error
description: Envelope search after 2026-12-21 failed to parse query
resource: agentmemory://observation/obs_my0m9vd5_b1de58bb6629
tags: ["CLI argument parsing", "email search", "commandrun"]
timestamp: 2026-12-23T21:00:21.641000+00:00
source: agentmemory
session_id: local-77fdd5c5849e9c665e94341a3eb7f88621b7ab9470b56351c82d67ee0eba74dc
importance: 3
confidence: 1
---
# Summary

The attempted Himalaya envelope search failed because the query and size option were combined incorrectly. No email results were retrieved; the command needs corrected argument ordering or quoting.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default after 2026-12-21 -s 200
- Himalaya returned parse error for query `after 2026-12-21 -s 200`
- Error states `-` was found where a space between filters, `and`, `or`, or end of input was expected
- The `-s 200` option was likely interpreted as part of the search query
- Secondary grep count for `│` returned 4
- Exit code was 0 because the pipeline ended with grep

## Concepts
- CLI argument parsing
- email search

_Importance: 3 · Confidence: 1_
