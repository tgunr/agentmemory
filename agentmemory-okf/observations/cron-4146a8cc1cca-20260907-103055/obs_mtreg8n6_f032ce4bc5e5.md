---
type: CommandRun
title: himalaya envelope list help documentation
description: Discovering CLI usage for listing and filtering email envelopes
resource: agentmemory://observation/obs_mtreg8n6_f032ce4bc5e5
tags: ["CLI filtering", "query language", "email envelope", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T15:32:36.921391+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_103055
importance: 2
confidence: 1
---
# Summary

The user queried the help documentation for the `himalaya envelope list` command to understand how to filter and sort email envelopes using the CLI. This reveals the syntax for complex queries involving logical operators and specific metadata like sender, recipient, and date.

## Facts
- Command: `himalaya envelope list [OPTIONS] [QUERY]...`
- Filter operators: `not`, `and`, `or`
- Filter conditions: `date`, `before`, `after`, `from`, `to`, `subject`, `body`, `flag`
- Sort syntax: `order by [kind] [order]` where kind is `date`, `from`, `to`, or `subject`
- Default folder is `INBOX`
- Configuration can be overridden via `-c/--config` or `HIMALAYA_CONFIG` env var

## Concepts
- CLI filtering
- query language
- email envelope
- himalaya CLI

_Importance: 2 · Confidence: 1_
