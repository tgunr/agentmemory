---
type: CommandRun
title: himalaya message read rejected unknown --preview flag
description: Terminal command attempted to read email message 370020 with invalid argument
resource: agentmemory://observation/obs_mxzwjymg_0324dbf0f8ac
tags: ["himalaya CLI", "command line argument parsing", "email client", "commandrun"]
timestamp: 2026-12-23T09:00:22.408246+00:00
source: agentmemory
session_id: local-0b2ffe407970f988a52e0cd253944826424c560bcec9a73649d1e4722c281845
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to read email message 370020 using himalaya with an unsupported --preview flag. The himalaya CLI rejected the argument and displayed its correct usage syntax. The shell pipeline returned exit code 0 despite the underlying himalaya failure.

## Facts
- Command: /opt/homebrew/bin/himalaya message read 370020 --account default --preview 2>&1 | head -80
- Tool: terminal, task_id: cron:4146a8cc1cca:13534abb802b4bab83c3659640ac5725
- himalaya error: unexpected argument '--preview' found
- Correct usage per himalaya: himalaya message read --account <NAME> <ID>
- Shell exit code was 0 due to pipe, though himalaya failed

## Concepts
- himalaya CLI
- command line argument parsing
- email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
