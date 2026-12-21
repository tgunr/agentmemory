---
type: CommandRun
title: Himalaya read command rejected --id flag
description: Terminal attempt to read message 112108 under the default account
resource: agentmemory://observation/obs_mtsk8kcw_5c337ae635ea
tags: ["Himalaya CLI", "CLI argument parsing", "email message retrieval", "commandrun"]
timestamp: 2026-09-08T11:02:22.731030+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_060058
importance: 2
confidence: 1
---
# Summary

The terminal command tried to read Himalaya message 112108 for the default account, but Himalaya does not accept --id as a flag for message read. The command failed with an argument-usage error, so no message content was returned and the reported exit code was misleadingly 0.

## Facts
- Command attempted: himalaya message read --account default --id 112108, with output piped through tail -n 80
- Himalaya returned an error saying --id is an unexpected argument
- Expected usage requires --account NAME and positional ID argument(s), not an --id flag
- Suggested workaround: pass --id as a value using '-- --id'
- Reported exit_code was 0 despite the error output
- No message content for 112108 was retrieved

## Concepts
- Himalaya CLI
- CLI argument parsing
- email message retrieval

_Importance: 2 · Confidence: 1_
