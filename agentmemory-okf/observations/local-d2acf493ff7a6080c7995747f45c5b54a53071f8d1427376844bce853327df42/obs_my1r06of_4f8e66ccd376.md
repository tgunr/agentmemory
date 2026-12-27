---
type: Error
title: Himalaya email search query syntax error
description: Query `since 2026-12-23` failed to parse
resource: agentmemory://observation/obs_my1r06of_4f8e66ccd376
tags: ["Himalaya CLI", "email search query syntax", "error"]
timestamp: 2026-12-24T16:00:33.999488+00:00
source: agentmemory
session_id: local-d2acf493ff7a6080c7995747f45c5b54a53071f8d1427376844bce853327df42
importance: 3
confidence: 1
---
# Summary

A cron-triggered himalaya email search failed because the query syntax `since 2026-12-23` is invalid. The parser expects a keyword like `subject` rather than a date filter using `since`. The query format needs correction to successfully retrieve recent emails.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 50 'since 2026-12-23'
- Error: cannot parse search emails query `since 2026-12-23`
- Parser expected `subject` keyword, found 'i' at position 1:2
- Exit code reported as 0 but error present in output

## Concepts
- Himalaya CLI
- email search query syntax

_Importance: 3 · Confidence: 1_
