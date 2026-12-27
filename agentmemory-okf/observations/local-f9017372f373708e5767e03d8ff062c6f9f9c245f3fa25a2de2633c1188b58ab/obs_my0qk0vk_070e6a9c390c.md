---
type: CommandRun
title: Himalaya envelope list CLI help
description: Checked available options for listing email envelopes
resource: agentmemory://observation/obs_my0qk0vk_070e6a9c390c
tags: ["Himalaya CLI", "email envelope listing", "CLI pagination", "commandrun"]
timestamp: 2026-12-23T23:00:13.808045+00:00
source: agentmemory
session_id: local-f9017372f373708e5767e03d8ff062c6f9f9c245f3fa25a2de2633c1188b58ab
importance: 2
confidence: 1
---
# Summary

The Himalaya CLI help for envelope listing was inspected successfully. It confirms standard pagination and mailbox selection options, with envelopes sorted newest first and a default page size of 25.

## Facts
- Command `/opt/homebrew/bin/himalaya envelope list --help` exited successfully with status 0
- Envelopes are ordered by date descending, most recent first
- Supports `--mailbox`, `--page`, `--page-size`, `--max-width`, `--recipient`, and `--has-attachment` options
- Default page size falls back to 25 when no config value is set
- `envelope search` is available for filtering and sorting with the shared search query DSL

## Concepts
- Himalaya CLI
- email envelope listing
- CLI pagination

_Importance: 2 · Confidence: 1_
