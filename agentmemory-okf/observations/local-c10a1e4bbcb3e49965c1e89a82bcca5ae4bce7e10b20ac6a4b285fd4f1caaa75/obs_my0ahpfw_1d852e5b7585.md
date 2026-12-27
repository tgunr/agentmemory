---
type: CommandRun
title: Himalaya email envelope search failed on date query syntax
description: Attempted to list emails for 2026-12-23 in default and Gmail accounts; both failed due to CLI argument parsing.
resource: agentmemory://observation/obs_my0ahpfw_1d852e5b7585
tags: ["himalaya CLI", "email envelope search", "CLI query syntax", "argument parsing", "commandrun"]
timestamp: 2026-12-23T15:30:31.820538+00:00
source: agentmemory
session_id: local-c10a1e4bbcb3e49965c1e89a82bcca5ae4bce7e10b20ac6a4b285fd4f1caaa75
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to search email envelopes for 2026-12-23 across two accounts. The himalaya CLI rejected the query because --page-size was treated as part of the search query, preventing retrieval of emails.

## Facts
- Ran himalaya envelope search for account default and account gmail with date 2026-12-23 and page-size 100.
- Both commands returned an error: cannot parse search emails query `date 2026-12-23 --page-size 100`.
- Parser expected a space between filters, `and`, `or`, or end of input when it encountered the hyphen in --page-size.
- Command output ended with exit_code 0 despite search errors; piped output showed the same error for both accounts.

## Concepts
- himalaya CLI
- email envelope search
- CLI query syntax
- argument parsing

_Importance: 3 · Confidence: 1_
