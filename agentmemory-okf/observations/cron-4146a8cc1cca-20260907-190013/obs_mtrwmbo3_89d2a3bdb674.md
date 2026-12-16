---
type: CommandRun
title: Failed himalaya message show command
description: Attempted to retrieve specific messages via terminal
resource: agentmemory://observation/obs_mtrwmbo3_89d2a3bdb674
tags: ["CLI subcommand error", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T00:01:13.871937+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_190013
importance: 2
confidence: 1
---
# Summary

The user attempted to display messages using an invalid 'show' subcommand in the himalaya CLI. The command failed, indicating the command syntax is incorrect or the subcommand does not exist.

## Facts
- Command executed: himalaya message show --account default 112098
- Error: unrecognized subcommand 'show'
- The himalaya CLI requires a valid subcommand for the 'message' context

## Concepts
- CLI subcommand error
- himalaya CLI

_Importance: 2 · Confidence: 1_
