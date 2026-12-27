---
type: CommandRun
title: Himalaya envelope list fails with invalid 'date' argument
description: Cron task attempting to list email envelopes for iCloud and Gmail on 2026-12-22
resource: agentmemory://observation/obs_mxzjoqlt_d9138aa75377
tags: ["Himalaya CLI", "email envelope listing", "CLI argument validation", "cron task", "commandrun"]
timestamp: 2026-12-23T03:00:10.289291+00:00
source: agentmemory
session_id: local-93f25e2cc0a76edefde9b15caadbb97cdf578c85aa3ae5144bcaec5623a00b2d
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to list email envelopes from iCloud (default) and Gmail accounts for date 2026-12-22 using the Himalaya CLI. The command failed because the `date` positional argument is not supported by the `himalaya envelope list` subcommand, producing exit code 2 for both accounts.

## Facts
- Himalaya CLI v2.1.0 installed via Homebrew on macOS aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command ran: himalaya envelope list --account default date 2026-12-22 --page-size 60 and same for gmail account
- Error: unexpected argument 'date' found for both default (iCloud) and gmail accounts
- Exit code 2, status error, duration 732ms

## Concepts
- Himalaya CLI
- email envelope listing
- CLI argument validation
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
