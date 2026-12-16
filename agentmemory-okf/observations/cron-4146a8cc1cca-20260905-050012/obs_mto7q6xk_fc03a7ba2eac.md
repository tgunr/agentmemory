---
type: CommandRun
title: Failed Himalaya message show command
description: Attempted to retrieve messages using himalaya CLI
resource: agentmemory://observation/obs_mto7q6xk_fc03a7ba2eac
tags: ["CLI subcommand error", "himalaya CLI", "commandrun"]
timestamp: 2026-09-05T10:01:05.428441+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_050012
importance: 2
confidence: 1
---
# Summary

The user attempted to list or show messages via the himalaya CLI, but the 'show' subcommand does not exist. The output indicates the command syntax is incorrect and suggests checking the help menu.

## Facts
- Command executed: himalaya message show --account default 112048
- Command failed with error: unrecognized subcommand 'show'
- The 'himalaya' CLI tool expects a different subcommand for message operations

## Concepts
- CLI subcommand error
- himalaya CLI

_Importance: 2 · Confidence: 1_
