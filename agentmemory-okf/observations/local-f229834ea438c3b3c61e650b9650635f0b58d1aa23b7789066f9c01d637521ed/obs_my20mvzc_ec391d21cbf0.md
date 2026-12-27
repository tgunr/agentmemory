---
type: CommandRun
title: himalaya envelope list command fails with unexpected argument error
description: CLI email client invoked with invalid 'date' argument
resource: agentmemory://observation/obs_my20mvzc_ec391d21cbf0
tags: ["himalaya CLI email client", "command line argument parsing", "commandrun"]
timestamp: 2026-12-24T20:30:09.768148+00:00
source: agentmemory
session_id: local-f229834ea438c3b3c61e650b9650635f0b58d1aa23b7789066f9c01d637521ed
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes via himalaya for Gmail on 2026-12-24, but failed because the 'date' argument is not supported by the 'envelope list' subcommand. The command usage shows no positional date argument is accepted.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-24 2>&1 | head -50
- Error: unexpected argument 'date' found
- himalaya envelope list does not accept a positional 'date' argument
- Exit code 0 (likely from head in pipeline), tool status ok
- task_id: cron:4146a8cc1cca:d4f40c0ee96c40b5bd289534e55b5025

## Concepts
- himalaya CLI email client
- command line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
