---
type: CommandRun
title: Himalaya envelope list failed on CLI syntax
description: Terminal query for mail envelopes after 2026-09-10 with JSON output failed to parse arguments
resource: agentmemory://observation/obs_mtxuzr48_60d776efde58
tags: ["Himalaya CLI", "envelope list", "CLI argument parsing", "mailbox filter syntax", "commandrun"]
timestamp: 2026-09-12T04:02:18.244929+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_230052
importance: 3
confidence: 1
---
# Summary

A terminal call tried to list mail envelopes with Himalaya using a date filter and JSON output. The Himalaya command failed argument parsing around the `after` date and `--page-size` options, expecting a boolean operator or end of input. The reported zero exit status is unreliable because the pipeline ended with tail.

## Facts
- Ran terminal command: himalaya envelope list --account default -o json after 2026-09-10 --page-size 100 2>&1 | tail -5
- Himalaya produced a parse error referencing `after 2026-09-10 --page-size 100` and stating expected `and`, `or`, or end of input
- The pipeline reported exit_code 0, but this is from the successful final tail command and does not show the Himalaya command succeeded
- Only the last five output lines were captured because of tail -5; no envelope list was returned

## Concepts
- Himalaya CLI
- envelope list
- CLI argument parsing
- mailbox filter syntax

_Importance: 3 · Confidence: 1_
