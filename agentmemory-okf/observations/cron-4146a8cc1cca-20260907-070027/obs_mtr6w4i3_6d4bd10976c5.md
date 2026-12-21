---
type: CommandRun
title: himalaya config subcommand not recognized
description: Attempted to read default account email via himalaya config get
resource: agentmemory://observation/obs_mtr6w4i3_6d4bd10976c5
tags: ["himalaya CLI", "email configuration", "CLI subcommand error", "commandrun"]
timestamp: 2026-09-07T12:01:01.127771+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_070027
importance: 2
confidence: 1
---
# Summary

Attempted to query the default account email using the himalaya CLI's config subcommand, but the installed version does not support a 'config' subcommand. The command should be replaced with a supported approach (e.g., --help or reading the config file directly) to retrieve account email settings.

## Facts
- Command: himalaya config get accounts.default.email 2>&1
- Output: error: unrecognized subcommand 'config'
- Usage shown: himalaya [OPTIONS] [COMMAND]
- Suggested: try '--help'
- Reported exit_code is 0 (likely masked by 2>&1 redirection)

## Concepts
- himalaya CLI
- email configuration
- CLI subcommand error

_Importance: 2 · Confidence: 1_
