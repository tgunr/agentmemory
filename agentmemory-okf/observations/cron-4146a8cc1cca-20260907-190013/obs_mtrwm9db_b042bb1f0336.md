---
type: CommandRun
title: Failed himalaya message command
description: Attempting to retrieve messages via himalaya CLI
resource: agentmemory://observation/obs_mtrwm9db_b042bb1f0336
tags: ["CLI subcommand error", "himalaya cli", "commandrun"]
timestamp: 2026-09-08T00:01:10.892879+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_190013
importance: 2
confidence: 1
---
# Summary

An attempt was made to display messages using the 'himalaya message show' subcommand, but the command failed because 'show' is not a valid subcommand for 'himalaya message'. The user needs to check the correct subcommand using '--help'.

## Facts
- Command executed: himalaya message show --account default 112101
- Command failed with error: unrecognized subcommand 'show'
- The himalaya CLI requires a valid subcommand after 'message'

## Concepts
- CLI subcommand error
- himalaya cli

_Importance: 2 · Confidence: 1_
