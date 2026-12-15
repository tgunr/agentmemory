---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempted to list emails from the default account after a specific date
resource: agentmemory://observation/obs_mtxngnlz_b47b6ae8f1a0
tags: ["CLI argument parsing", "Himalaya CLI", "email search query syntax", "commandrun"]
timestamp: 2026-09-12T00:31:29.920909+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_193018
importance: 2
confidence: 1
---
# Summary

The attempt to list email envelopes using the Himalaya CLI failed because the command-line arguments were incorrectly interpreted as part of the search query string. The CLI parser failed to distinguish between the search criteria and the tool flags.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-11 --page-size 30
- The error is a parsing error in the search query
- Parser expected 'and', 'or', or end of input instead of '--page-size'

## Concepts
- CLI argument parsing
- Himalaya CLI
- email search query syntax

_Importance: 2 · Confidence: 1_
