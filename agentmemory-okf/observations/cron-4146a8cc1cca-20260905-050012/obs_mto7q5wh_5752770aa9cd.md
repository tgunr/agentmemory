---
type: CommandRun
title: Failed himalaya message show command
description: Attempted to view account messages via terminal
resource: agentmemory://observation/obs_mto7q5wh_5752770aa9cd
tags: ["CLI subcommand error", "himalaya CLI", "commandrun"]
timestamp: 2026-09-05T10:01:04.092752+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_050012
importance: 2
confidence: 1
---
# Summary

An attempt was made to list messages for a specific account using the himalaya CLI. The command failed because 'show' is not a valid subcommand for the message module.

## Facts
- Command 'himalaya message show --account default 112049' failed
- Error: unrecognized subcommand 'show'
- The 'himalaya message' tool requires a valid subcommand

## Concepts
- CLI subcommand error
- himalaya CLI

_Importance: 2 · Confidence: 1_
