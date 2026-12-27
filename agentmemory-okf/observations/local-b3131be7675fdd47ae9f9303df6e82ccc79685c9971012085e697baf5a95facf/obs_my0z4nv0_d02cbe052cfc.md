---
type: CommandRun
title: himalaya envelope search --help output
description: Retrieved CLI help for himalaya email envelope search
resource: agentmemory://observation/obs_my0z4nv0_d02cbe052cfc
tags: ["himalaya CLI", "email envelope search", "query DSL", "commandrun"]
timestamp: 2026-12-24T03:00:13.644968+00:00
source: agentmemory
session_id: local-b3131be7675fdd47ae9f9303df6e82ccc79685c9971012085e697baf5a95facf
importance: 2
confidence: 1
---
# Summary

Ran the himalaya envelope search help command to learn available query syntax and options. The tool supports rich filtering and sorting across mailboxes and accounts, useful for email search tasks.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help (exit 0)
- Searches envelopes using shared query DSL with filter/sort on Date header
- Conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft); combinable with and/or/not and parentheses
- Sort syntax: order by date|from|to|subject [asc|desc]
- Options: -m/--mailbox, -p/--page (default 1), -s/--page-size (default 25), -w/--max-width, -r/--recipient, --has-attachment, -c/--config, -a/--account

## Concepts
- himalaya CLI
- email envelope search
- query DSL

_Importance: 2 · Confidence: 1_
