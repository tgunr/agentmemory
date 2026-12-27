---
type: CommandRun
title: himalaya email CLI folder and search commands fail
description: Terminal command run against gmail account failed on both subcommands
resource: agentmemory://observation/obs_mxxsh9zu_5f62e69ced13
tags: ["himalaya email CLI", "command-line email client", "subcommand not found", "query parsing error", "commandrun"]
timestamp: 2026-12-21T21:30:46.362923+00:00
source: agentmemory
session_id: local-b723abf30f247e1942fec4ab98362521c3597331d5f017c9c38df4ac35144b74
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to list mail folders and search emails using the himalaya CLI for a gmail account dated 2026-12-21. Both subcommands failed: 'folder' is not a recognized subcommand, and 'envelope search' does not accept --folder, --date, or --page-size flags, instead expecting query terms like date:, after:, from:, etc. The overall exit code was 0 because errors were piped through head/tail with an echo separator.

## Facts
- Command: /opt/homebrew/bin/himalaya folder list --account gmail
- Error 1: unrecognized subcommand 'folder' - himalaya does not have a folder subcommand
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail --folder "[Gmail]/All Mail" --date 2026-12-21 --page-size 60
- Error 2: cannot parse search query --folder [Gmail]/All Mail --date 2026-12-21 --page-size 60; expected not, date, after, from, to, subject, body, flag, or nested filter
- Account: gmail; target date: 2026-12-21; folder: [Gmail]/All Mail
- Exit code 0 despite errors due to piping through head/tail and echo separator

## Concepts
- himalaya email CLI
- command-line email client
- subcommand not found
- query parsing error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
