---
type: CommandRun
title: himalaya envelope list rejects --folder flag
description: CLI error when attempting to list Gmail INBOX envelopes
resource: agentmemory://observation/obs_mxvpfxxg_fdb7ecdc06b7
tags: ["himalaya CLI", "email client", "command-line argument validation", "commandrun"]
timestamp: 2026-12-20T10:30:12.867016+00:00
source: agentmemory
session_id: local-fc2b3df2248f135e86f2651144f1c61ada0382d2c646adc92763aaf90aa1c29f
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes from a specific Gmail folder using the himalaya CLI, but the envelope list subcommand does not accept a --folder flag. The tool returned a usage error indicating only --account is supported, meaning folder-scoped envelope listing is not available through this command.

## Facts
- Command attempted: cd /tmp && /opt/homebrew/bin/himalaya envelope list --account gmail --folder INBOX --page-size 25 2>&1 | head -60
- Error returned: unexpected argument '--folder' found
- Supported usage per error: himalaya envelope list --account <NAME>
- Exit code: 0 despite stderr error output

## Concepts
- himalaya CLI
- email client
- command-line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
