---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempting to list envelopes after a specific date
resource: agentmemory://observation/obs_muwos5vk_7f8a05cc7049
tags: ["CLI argument error", "himalaya CLI", "email envelope filtering", "commandrun"]
timestamp: 2026-10-06T13:00:22.589896+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20261006_080011
importance: 3
confidence: 1
---
# Summary

The user attempted to filter email envelopes by date using the `himalaya` CLI, but the command syntax was incorrect. The tool's usage instructions were printed, indicating that 'after' is not a supported positional argument for this subcommand.

## Facts
- The command `himalaya envelope list --account default after 2026-10-05` failed.
- The `himalaya` CLI tool does not recognize 'after' as a valid argument for the `envelope list` command.
- The exit code was 0 despite the CLI returning an error message to stderr.

## Concepts
- CLI argument error
- himalaya CLI
- email envelope filtering

_Importance: 3 · Confidence: 1_
