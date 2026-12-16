---
type: CommandRun
title: Himalaya envelope search help
description: Exploring CLI syntax for the himalaya email client
resource: agentmemory://observation/obs_mxopp9gq_d51990fecc19
tags: ["CLI help documentation", "Query DSL", "Email protocol backends", "himalaya", "commandrun"]
timestamp: 2026-12-15T13:03:04.490227+00:00
source: agentmemory
session_id: local-7b11e82527e3642aabbe6040ef16e72cc9032cccc896075bacbfd0df6e45c892
importance: 2
confidence: 1
---
# Summary

The user ran the help command for the 'himalaya envelope search' tool to understand the query DSL and available CLI flags. This provides the necessary syntax for filtering and sorting email envelopes across different backends.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help
- Supports a shared search query DSL regardless of backend
- Query conditions include: date, after, from, to, subject, body, and flag (seen|answered|flagged|draft)
- Supports boolean operators: and, or, not, and grouping with parentheses
- Supports sorting via 'order by' (date, from, to, subject)
- Options: --mailbox, --page, --page-size, --recipient, --has-attachment, --config, --account, --backend (auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp), and --json

## Concepts
- CLI help documentation
- Query DSL
- Email protocol backends
- himalaya

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
