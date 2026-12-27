---
type: CommandRun
title: himalaya envelope list fails with unexpected date argument
description: Terminal command returned exit code 2 on macOS
resource: agentmemory://observation/obs_my2dhtod_56bbb598b09b
tags: ["himalaya CLI", "command-line argument parsing", "email envelope listing", "commandrun"]
timestamp: 2026-12-25T02:30:08.509989+00:00
source: agentmemory
session_id: local-e2f7fb32638cefce5aa56e74ff802c1b094c058629f098dfa78b732b247e9243
importance: 5
confidence: 1
---
# Summary

A terminal command tried to query himalaya envelopes for a specific date, but the CLI does not accept a positional date argument for the envelope list subcommand. The version check succeeded, confirming v2.1.0 with multiple mail backend features, but the list call failed with exit code 2.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Enabled features include smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command attempted: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25 date 2026-12-24
- CLI rejected 'date' as an unexpected argument; usage is himalaya envelope list [OPTIONS]
- Exit code was 2, duration 674 ms

## Concepts
- himalaya CLI
- command-line argument parsing
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
