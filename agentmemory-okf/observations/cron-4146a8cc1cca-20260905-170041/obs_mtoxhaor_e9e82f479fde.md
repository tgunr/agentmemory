---
type: Error
title: himalaya message show subcommand unrecognized for 4 message IDs
description: Attempt to read email messages 112072, 112071, 112049, 112053 failed; CLI syntax wrong
resource: agentmemory://observation/obs_mtoxhaor_e9e82f479fde
tags: ["himalaya CLI", "email message retrieval", "CLI subcommand error", "shell loop over IDs", "error"]
timestamp: 2026-09-05T22:02:00.407154+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_170041
importance: 3
confidence: 1
---
# Summary

The agent tried to fetch four email messages by ID using `himalaya message show`, but the himalaya version installed does not support a `show` subcommand under `message`. All four iterations errored identically and produced no message bodies, so the command must be corrected before the messages can be inspected.

## Facts
- Command: for id in 112072 112071 112049 112053; do himalaya message show --account default "$id"; done
- All four invocations errored with: "unrecognized subcommand 'show'"
- CLI usage replied: "Usage: himalaya message [OPTIONS] <COMMAND>"
- Shell exit code was 0 despite the per-message errors; stderr field null
- No message content was retrieved; the loop must be re-run with a valid himalaya subcommand (e.g. `message read` or check `himalaya message --help`)

## Concepts
- himalaya CLI
- email message retrieval
- CLI subcommand error
- shell loop over IDs

_Importance: 3 · Confidence: 1_
