---
type: CommandRun
title: himalaya envelope list fails with unexpected 'date' argument
description: CLI email listing command rejected positional date argument for both default and gmail accounts
resource: agentmemory://observation/obs_mxxultw2_618d258cb425
tags: ["himalaya CLI", "CLI argument parsing error", "email envelope listing", "commandrun"]
timestamp: 2026-12-21T22:30:18.002778+00:00
source: agentmemory
session_id: local-165dd118d87fbf1f701bb8df20afa7f541c2f5ddc8d7e89c1699dccb9878f525
importance: 2
confidence: 1
---
# Summary

A shell loop attempted to list email envelopes for two himalaya accounts using a positional date argument, but the himalaya CLI's 'envelope list' subcommand does not accept a positional 'date' argument, causing the same usage error for both accounts. The command's filtering pipeline (grep -v for newsletters and services) never executed because the underlying tool call failed.

## Facts
- Tool: terminal, command ran a for loop over accounts 'default' and 'gmail'
- Command: /opt/homebrew/bin/himalaya envelope list --account $acct date 2026-12-21 --page-size 100
- Error for both accounts: 'error: unexpected argument 'date' found'
- Usage hint: himalaya envelope list [OPTIONS] — date is not a positional argument
- Command also piped output through grep -v to filter senders like Amazon, Prime Video, Etsy, Starlink, FedEx, etc.
- Exit code was 0 despite the error output

## Concepts
- himalaya CLI
- CLI argument parsing error
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
