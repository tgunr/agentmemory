---
type: CommandRun
title: himalaya envelope list rejects --folder argument
description: CLI error when listing envelopes with folder filter
resource: agentmemory://observation/obs_mxvpfxsq_58b09337f310
tags: ["himalaya CLI", "command line argument validation", "commandrun"]
timestamp: 2026-12-20T10:30:12.696619+00:00
source: agentmemory
session_id: local-fc2b3df2248f135e86f2651144f1c61ada0382d2c646adc92763aaf90aa1c29f
importance: 2
confidence: 1
---
# Summary

Attempted to list email envelopes using himalaya CLI with a --folder INBOX filter, but the envelope list subcommand does not accept a --folder argument. The tool returned a usage error showing only --account is supported. No envelopes were listed; the command failed due to invalid arguments.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --folder INBOX --page-size 25
- Error: unexpected argument '--folder' found for himalaya envelope list
- Correct usage per error: himalaya envelope list --account <NAME>
- Binary path: /opt/homebrew/bin/himalaya
- Working directory: /private/tmp
- Exit code: 0

## Concepts
- himalaya CLI
- command line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
