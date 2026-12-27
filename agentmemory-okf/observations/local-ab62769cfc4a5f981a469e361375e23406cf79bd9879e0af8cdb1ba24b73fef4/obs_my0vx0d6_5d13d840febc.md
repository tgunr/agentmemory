---
type: CommandRun
title: himalaya envelope list/search --help
description: Inspect CLI options for listing and searching mail envelopes
resource: agentmemory://observation/obs_my0vx0d6_5d13d840febc
tags: ["himalaya CLI", "email envelope search", "query DSL", "commandrun"]
timestamp: 2026-12-24T01:30:17.754713+00:00
source: agentmemory
session_id: local-ab62769cfc4a5f981a469e361375e23406cf79bd9879e0af8cdb1ba24b73fef4
importance: 2
confidence: 1
---
# Summary

Ran himalaya help for envelope list and search to understand available filtering and pagination options. Both commands succeeded with exit code 0. Key capabilities: date/recipient/subject/body/flag filtering with boolean logic, sorting, mailbox selection, and pagination.

## Facts
- Command: cd ~; /opt/homebrew/bin/himalaya envelope list --help; /opt/homebrew/bin/himalaya envelope search --help
- Exit code 0, no errors
- envelope list: -m mailbox, -p page, -s page-size, -w max-width, -r recipient, --has-attachment, -c config; envelopes ordered by date descending
- envelope search: positional QUERY supports date/after/from/to/subject/body/flag filters combined with and/or/not and parentheses; sort via 'order by date|from|to|subject [asc|desc]'
- Search has same mailbox/page/page-size/max-width/recipient options as list

## Concepts
- himalaya CLI
- email envelope search
- query DSL

_Importance: 2 · Confidence: 1_
