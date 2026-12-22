---
type: CommandRun
title: himalaya envelope search query parse failure
description: Terminal command failed while searching emails for default and gmail accounts
resource: agentmemory://observation/obs_mxxum0z0_a024a18f735e
tags: ["himalaya CLI", "email search query parsing", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-21T22:30:27.180288+00:00
source: agentmemory
session_id: local-165dd118d87fbf1f701bb8df20afa7f541c2f5ddc8d7e89c1699dccb9878f525
importance: 5
confidence: 1
---
# Summary

A terminal loop attempted himalaya envelope search for the default and gmail accounts on 2026-12-21 with page-size and width flags. The himalaya query parser rejected `--page-size 100 -w 200` after the date token, expecting spaces between filters or logical operators. The command exited with code 1 for both accounts.

## Facts
- Command: for acct in default gmail; do echo "=== $acct ==="; /opt/homebrew/bin/himalaya envelope search --account $acct date 2026-12-21 --page-size 100 -w 200 2&>1; done
- Exit code: 1
- Error: cannot parse search emails query `date 2026-12-21 --page-size 100 -w 200`
- Parser detail: found '-' expected space between filters, `and`, `or`, or end of input
- Affected accounts: default, gmail
- Duration: 1045 ms; status: error

## Concepts
- himalaya CLI
- email search query parsing
- command-line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
