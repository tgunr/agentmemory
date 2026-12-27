---
type: CommandRun
title: Himalaya CLI 'message peek' subcommand not recognized (exit 2)
description: Terminal attempt to read Gmail/default emails via himalaya failed on invalid subcommand
resource: agentmemory://observation/obs_my07atvb_2c3e1ece2eca
tags: ["himalaya CLI", "email message retrieval", "CLI subcommand error", "exit code 2", "commandrun"]
timestamp: 2026-12-23T14:01:12.119310+00:00
source: agentmemory
session_id: local-110f57d629d55910ea800db87fedd0b011fb96e375ca4f28f0b65878edb19ff6
importance: 2
confidence: 1
---
# Summary

An agent tried to read two email messages (IDs 114935 in the gmail account and 370058/370057 in the default account) using the himalaya CLI's "message peek" subcommand. The command failed because this himalaya version does not recognize "peek" as a subcommand, so no email content was retrieved and the next step should use the correct himalaya subcommand (e.g., via "himalaya message --help").

## Facts
- Command run: "himalaya message peek --account gmail 114935; himalaya message peek --account default 370058 370057" with timeout 20
- Both himalaya invocations failed with exit code 2 and "error: unrecognized subcommand 'peek'"
- CLI usage printed: "Usage: himalaya message [OPTIONS] <COMMAND>" indicating a different subcommand naming/version than 'peek'
- Task context: cron job a9b330e497a5 / task 1983e55f90c544d9ae73f27f545c541f, tool_call_id call_f7b26fff5b564bafaaa12cd3df351c2e

## Concepts
- himalaya CLI
- email message retrieval
- CLI subcommand error
- exit code 2

_Importance: 2 · Confidence: 1_
