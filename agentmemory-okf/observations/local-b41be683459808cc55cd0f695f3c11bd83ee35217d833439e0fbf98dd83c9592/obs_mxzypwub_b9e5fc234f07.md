---
type: CommandRun
title: Himalaya email search query parse failure
description: Cron task attempted to list recent mail but the search query syntax was invalid
resource: agentmemory://observation/obs_mxzypwub_b9e5fc234f07
tags: ["Himalaya CLI", "email search query syntax", "stderr redirection and shell piping", "cron task execution", "commandrun"]
timestamp: 2026-12-23T10:00:59.267442+00:00
source: agentmemory
session_id: local-b41be683459808cc55cd0f695f3c11bd83ee35217d833439e0fbf98dd83c9592
importance: 3
confidence: 1
---
# Summary

A cron job ran a Himalaya envelope search for the default account after 2026-12-22 with page-size 50. The CLI rejected the combined input because --page-size 50 was parsed as part of the search email filter, producing a syntax error. Although the command reported exit_code 0, the output contained an error, so the email listing did not succeed.

## Facts
- Terminal command invoked /opt/homebrew/bin/himalaya envelope search for account default with date filter after 2026-12-22 and page-size 50, piping stderr to stdout then tail -40.
- Himalaya returned a parse error: cannot parse search emails query `after 2026-12-22 --page-size 50`; the parser expected a space between filters, `and`, `or`, or end of input at the hyphen in --page-size.
- The tool reported status ok and exit_code 0, but the captured output contained the error, indicating the command failed despite the zero exit code.

## Concepts
- Himalaya CLI
- email search query syntax
- stderr redirection and shell piping
- cron task execution

_Importance: 3 · Confidence: 1_
