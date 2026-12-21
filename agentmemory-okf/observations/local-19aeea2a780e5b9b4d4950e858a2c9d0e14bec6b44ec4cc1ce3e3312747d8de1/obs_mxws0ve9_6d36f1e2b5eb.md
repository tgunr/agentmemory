---
type: CommandRun
title: Himalaya envelope list fails with invalid 'date' argument
description: Terminal command run in /Users/davec for default and gmail accounts
resource: agentmemory://observation/obs_mxws0ve9_6d36f1e2b5eb
tags: ["himalaya CLI", "email envelope listing", "command-line argument validation", "commandrun"]
timestamp: 2026-12-21T04:30:14.769547+00:00
source: agentmemory
session_id: local-19aeea2a780e5b9b4d4950e858a2c9d0e14bec6b44ec4cc1ce3e3312747d8de1
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes from two himalaya accounts (default and gmail) for date 2026-12-20, but the 'date' argument is not supported by the 'envelope list' subcommand, causing both invocations to fail with usage errors despite exit code 0.

## Facts
- Command: himalaya envelope list --account default date 2026-12-20 --page-size 60
- Command: himalaya envelope list --account gmail date 2026-12-20 --page-size 60
- Both commands returned error: unexpected argument 'date' found
- Exit code was 0 despite error output in stderr
- Duration: 255ms; Task ID: cron:4146a8cc1cca:218a9ed98260403092a46d69fd7c271e

## Concepts
- himalaya CLI
- email envelope listing
- command-line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
