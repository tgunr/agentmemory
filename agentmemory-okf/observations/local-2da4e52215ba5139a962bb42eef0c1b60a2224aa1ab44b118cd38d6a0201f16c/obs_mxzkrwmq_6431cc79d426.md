---
type: CommandRun
title: himalaya envelope list --help usage details
description: Terminal command run in cron task 4146a8cc1cca to inspect himalaya CLI options for listing mail envelopes
resource: agentmemory://observation/obs_mxzkrwmq_6431cc79d426
tags: ["himalaya CLI", "mail envelope listing", "CLI options and paging defaults", "commandrun"]
timestamp: 2026-12-23T03:30:37.682117+00:00
source: agentmemory
session_id: local-2da4e52215ba5139a962bb42eef0c1b60a2224aa1ab44b118cd38d6a0201f16c
importance: 1
confidence: 1
---
# Summary

The agent ran a help command for himalaya's envelope list subcommand to learn its CLI flags and defaults. This was exploratory reconnaissance of the mail CLI before any actual listing or filtering. The output confirmed useful configuration and paging behavior for later use.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help, exit code 0, no error
- himalaya envelope list shows envelopes for the active account across backends, ordered by date descending (most recent first)
- Options include -m/--mailbox NAME (looked up via mailbox.alias case-insensitively, raw backend ids accepted, default falls back to inbox alias), -p/--page N starting at 1, -s/--page-size N (uses merged envelope.list.page-size config, hard fallback 25), -w/--max-width COLUMNS, -r/--recipient to render To instead of From, --has-attachment to populate ATT column (opt-in, may cost extra lookup per envelope), -c/--config PATH to override config file
- Filtering/sorting is done via envelope search with a shared search query DSL

## Concepts
- himalaya CLI
- mail envelope listing
- CLI options and paging defaults

_Importance: 1 · Confidence: 1_
