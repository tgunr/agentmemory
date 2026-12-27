---
type: CommandRun
title: Himalaya email search failed due query parsing
description: Cron task searched default account for subject Smithery with page size 10
resource: agentmemory://observation/obs_mxztcu7k_68eb8e2a6fab
tags: ["Himalaya CLI", "email search query", "CLI option placement", "command-line parsing", "commandrun"]
timestamp: 2026-12-23T07:30:51.248885+00:00
source: agentmemory
session_id: local-30e5dccc40c5149e88149f8b1bbf5370b30edda6468ea21d53982a120a9e2c20
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to search email in the default Himalaya account for messages with subject Smithery and a page size of 10. Himalaya rejected the arguments by treating the page-size option as part of the search query, so no email results were retrieved; the correct CLI syntax likely needs to separate options from the query.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope search --account default "subject Smithery" --page-size 10 and piped output through head -12.
- Himalaya returned: Error: cannot parse search emails query `subject Smithery --page-size 10`.
- Parser pointed at the hyphen in --page-size, saying found '-' expected space between filters, and, or, or end of input.
- Tool reported status ok and exit_code 0 despite the error text.

## Concepts
- Himalaya CLI
- email search query
- CLI option placement
- command-line parsing

_Importance: 3 · Confidence: 1_
