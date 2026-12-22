---
type: CommandRun
title: himalaya envelope help output
description: Inspecting envelope management subcommand for himalaya email CLI
resource: agentmemory://observation/obs_mtrhmmmu_00c827cf32ec
tags: ["email CLI", "himalaya", "envelope management", "command-line interface", "commandrun"]
timestamp: 2026-09-07T17:01:33.838534+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_120006
importance: 3
confidence: 1
---
# Summary

The user queried the help output for the `himalaya envelope` subcommand to understand envelope management in the himalaya email CLI. The output shows that envelopes can be listed or threaded, with options for config path, output format (plain or json), debug logging, and trace logging. This information is relevant for integrating or scripting email envelope operations.

## Facts
- Command: himalaya envelope --help 2>&1 | grep -v "^20[0-9][0-9]-"
- Subcommands: list, thread, help
- Options: --config, --output (plain/json), --debug, --trace, --help, --version
- An envelope contains an identifier, flags, and few headers from a message
- Exit code 0, no error

## Concepts
- email CLI
- himalaya
- envelope management
- command-line interface

_Importance: 3 · Confidence: 1_
