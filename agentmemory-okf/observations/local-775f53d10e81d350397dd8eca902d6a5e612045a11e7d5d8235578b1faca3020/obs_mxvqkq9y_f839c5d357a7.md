---
type: CommandRun
title: Himalaya email search returns empty results
description: Gmail account envelope search after 2026-12-18 page 2
resource: agentmemory://observation/obs_mxvqkq9y_f839c5d357a7
tags: ["himalaya CLI email client", "Gmail envelope search", "terminal command pipeline", "commandrun"]
timestamp: 2026-12-20T11:01:55.842274+00:00
source: agentmemory
session_id: local-775f53d10e81d350397dd8eca902d6a5e612045a11e7d5d8235578b1faca3020
importance: 3
confidence: 1
---
# Summary

The terminal ran a himalaya envelope search against the Gmail account for emails dated after 2026-12-18 on page 2 with 60 results per page, filtering out "Re: Hermes Agent" replies. The query returned no matching emails, displaying only the table header row. The command completed successfully with exit code 0.

## Facts
- Executed himalaya CLI email client at /opt/homebrew/bin/himalaya
- Searched Gmail account envelopes after 2026-12-18, page 2, page size 60
- Piped output through grep -v "Re: Hermes Agent" and head -60
- Result table was empty with only headers shown
- Command exited with code 0 (success)

## Concepts
- himalaya CLI email client
- Gmail envelope search
- terminal command pipeline

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
