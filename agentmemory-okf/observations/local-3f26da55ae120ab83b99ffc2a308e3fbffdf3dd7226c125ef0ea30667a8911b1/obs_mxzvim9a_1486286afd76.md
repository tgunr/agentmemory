---
type: CommandRun
title: Himalaya envelope search help inspected
description: Reviewed CLI query DSL and search options
resource: agentmemory://observation/obs_mxzvim9a_1486286afd76
tags: ["Himalaya CLI", "email search", "query DSL", "commandrun"]
timestamp: 2026-12-23T08:31:20.110588+00:00
source: agentmemory
session_id: local-3f26da55ae120ab83b99ffc2a308e3fbffdf3dd7226c125ef0ea30667a8911b1
importance: 2
confidence: 1
---
# Summary

The help output documents how to query Himalaya envelopes, including available filters, boolean grouping, sorting, pagination, mailbox selection, and rendering options.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help
- Searches envelopes for the active account using a shared query DSL
- Conditions include date, after, from, to, subject, body, and flag filters
- Filters can be combined with and, or, not and grouped with parentheses
- Sorting supports order by date, from, to, or subject with asc or desc
- Options include mailbox, page, page-size, max-width, and recipient display

## Concepts
- Himalaya CLI
- email search
- query DSL

_Importance: 2 · Confidence: 1_
