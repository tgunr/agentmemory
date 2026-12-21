---
type: CommandRun
title: himalaya CLI: envelope subcommands are only list and thread
description: Help output confirms no "envelope read" subcommand; read attempt failed
resource: agentmemory://observation/obs_mtems72j_e89a46803c93
tags: ["himalaya CLI", "email envelope", "CLI subcommands", "config file override", "output format json", "commandrun"]
timestamp: 2026-08-29T17:04:51.400730+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_120002
importance: 3
confidence: 1
---
# Summary

The agent probed the himalaya email CLI to learn the envelope interface and attempted to read envelope 111628 in the default account. The read failed because hismalaya's envelope group only exposes list and thread; reading individual messages must be done via a different subcommand (e.g., message read) rather than envelope read.

## Facts
- himalaya binary path is /opt/homebrew/bin/himalaya
- `himalaya envelope` supports only the subcommands: list, thread, help
- `himalaya envelope read --account default 111628` fails with: error: unrecognized subcommand 'read' (tip suggests 'thread')
- Global options include -c/--config <PATH> (env: HIMALAYA_CONFIG) which merges multiple config files, and -o/--output <FORMAT> with json among possible values
- An envelope contains a backend-given identifier, flags, and a few message headers
- Usage forms: `himalaya envelope list` and `himalaya envelope thread` for searching/sorting
- Command exit_code reported as 0 despite the subcommand error

## Concepts
- himalaya CLI
- email envelope
- CLI subcommands
- config file override
- output format json

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
