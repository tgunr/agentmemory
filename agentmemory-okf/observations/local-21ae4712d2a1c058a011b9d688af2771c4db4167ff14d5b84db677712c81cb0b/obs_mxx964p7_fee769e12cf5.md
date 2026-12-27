---
type: CommandRun
title: himalaya envelope list fails due to unsupported --folder flag
description: Terminal command error: unexpected argument '--folder'
resource: agentmemory://observation/obs_mxx964p7_fee769e12cf5
tags: ["himalaya CLI", "command-line argument validation", "email envelope listing", "commandrun"]
timestamp: 2026-12-21T12:30:13.579632+00:00
source: agentmemory
session_id: local-21ae4712d2a1c058a011b9d688af2771c4db4167ff14d5b84db677712c81cb0b
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes using the himalaya CLI with a --folder INBOX flag, but the himalaya envelope list subcommand does not support --folder and only accepts --account <NAME>. The command produced a usage error, though the pipeline exit code was 0.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --folder INBOX --page-size 25 >&1 | head -60
- Error: unexpected argument '--folder' found
- Correct usage: himalaya envelope list --account <NAME>
- Exit code: 0, status: ok, duration: 200ms
- Task ID: cron:4146a8cc1cca:1ff6a0246cb3403694adf74942903a9a

## Concepts
- himalaya CLI
- command-line argument validation
- email envelope listing

_Importance: 3 · Confidence: 1_
