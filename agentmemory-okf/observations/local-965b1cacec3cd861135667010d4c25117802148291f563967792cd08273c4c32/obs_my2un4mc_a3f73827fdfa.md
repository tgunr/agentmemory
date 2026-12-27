---
type: CommandRun
title: himalaya envelope list rejects date argument
description: Terminal command attempted to list email envelopes by date using himalaya CLI
resource: agentmemory://observation/obs_my2un4mc_a3f73827fdfa
tags: ["himalaya CLI", "command-line argument parsing", "email envelope listing", "commandrun"]
timestamp: 2026-12-25T10:30:09.444491+00:00
source: agentmemory
session_id: local-965b1cacec3cd861135667010d4c25117802148291f563967792cd08273c4c32
importance: 3
confidence: 1
---
# Summary

A terminal command was run to check the himalaya version and list email envelopes for December 25 and 24, 2026. The version check succeeded, but the envelope list subcommand rejected the date argument because himalaya's CLI does not support filtering by date through that positional argument, revealing the correct syntax requires options only.

## Facts
- himalaya v2.1.0 is installed at /opt/homebrew/bin/himalaya on macos aarch64 with smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir features
- Command: himalaya envelope list --account default date 2026-12-25 returned error: unexpected argument 'date' found
- Same error occurred for date 2026-12-24
- himalaya envelope list does not accept a positional date argument; usage shows only [OPTIONS]
- Exit code was 0 despite error output; duration 1676ms

## Concepts
- himalaya CLI
- command-line argument parsing
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
