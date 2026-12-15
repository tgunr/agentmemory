---
type: CommandRun
title: Failed himalaya message command
description: Attempted to show a specific message using himalaya CLI
resource: agentmemory://observation/obs_mto6o4v8_65532ee489bc
tags: ["CLI subcommand error", "himalaya CLI", "commandrun"]
timestamp: 2026-09-05T09:31:29.824668+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_043029
importance: 2
confidence: 1
---
# Summary

The attempt to retrieve a specific message via the himalaya CLI failed because the 'show' subcommand does not exist. The user needs to consult the '--help' documentation for the correct message subcommand.

## Facts
- Command executed: himalaya message show --account default id 112050
- The 'show' subcommand is unrecognized by the himalaya CLI
- The CLI expects a different subcommand under 'himalaya message'

## Concepts
- CLI subcommand error
- himalaya CLI

_Importance: 2 · Confidence: 1_
