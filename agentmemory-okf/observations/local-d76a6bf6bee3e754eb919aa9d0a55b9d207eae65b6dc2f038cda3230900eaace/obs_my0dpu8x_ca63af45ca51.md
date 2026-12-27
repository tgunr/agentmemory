---
type: CommandRun
title: Himalaya envelope search CLI help
description: Inspected usage and query options for himalaya envelope search
resource: agentmemory://observation/obs_my0dpu8x_ca63af45ca51
tags: ["himalaya CLI", "email search DSL", "commandrun"]
timestamp: 2026-12-23T17:00:50.145959+00:00
source: agentmemory
session_id: local-d76a6bf6bee3e754eb919aa9d0a55b9d207eae65b6dc2f038cda3230900eaace
importance: 2
confidence: 1
---
# Summary

The help output documents how to query email envelopes with Himalaya. It confirms the supported filter and sort syntax plus pagination and mailbox display options, which can be used to construct future email search commands.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --help
- Searches envelopes for the active account using the shared search query DSL
- Conditions include date, after, from, to, subject, body, and flag
- Conditions can be combined with and, or, not and grouped with parentheses
- Sorting supports order by date, from, to, or subject with asc or desc
- Options include mailbox, page, page-size, max-width, and recipient
- Default page is 1; default page size uses merged config or falls back to 25

## Concepts
- himalaya CLI
- email search DSL

_Importance: 2 · Confidence: 1_
