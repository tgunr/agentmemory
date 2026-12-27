---
type: CommandRun
title: Checked himalaya envelope search help
description: CLI usage for searching email envelopes
resource: agentmemory://observation/obs_mxzjoshw_0f9425ad4ff3
tags: ["himalaya", "email CLI", "envelope search DSL", "commandrun"]
timestamp: 2026-12-23T03:00:12.740181+00:00
source: agentmemory
session_id: local-93f25e2cc0a76edefde9b15caadbb97cdf578c85aa3ae5144bcaec5623a00b2d
importance: 2
confidence: 1
---
# Summary

Ran himalaya's envelope search help to inspect its query DSL and CLI options. The command succeeded and documented filtering, sorting, mailbox selection, pagination, and rendering options.

## Facts
- Command `/opt/homebrew/bin/himalaya envelope search --help` exited successfully (0)
- Supports query conditions: date, after, from, to, subject, body, flag; combined with and/or/not and parentheses
- Supports sorting with `order by date|from|to|subject [asc|desc]`
- Options include --mailbox, --page, --page-size, --max-width, and --recipient

## Concepts
- himalaya
- email CLI
- envelope search DSL

_Importance: 2 · Confidence: 1_
