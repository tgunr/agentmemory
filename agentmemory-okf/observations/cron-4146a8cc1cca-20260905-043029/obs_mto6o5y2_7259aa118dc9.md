---
type: CommandRun
title: Failed attempt to show Himalaya message
description: Attempting to retrieve a specific message using the himalaya CLI
resource: agentmemory://observation/obs_mto6o5y2_7259aa118dc9
tags: ["CLI subcommand error", "himalaya CLI", "commandrun"]
timestamp: 2026-09-05T09:31:31.220983+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_043029
importance: 2
confidence: 1
---
# Summary

An attempt was made to retrieve a specific message using the 'show' subcommand of the himalaya CLI, but the command failed because 'show' is not a valid subcommand. The user needs to check the correct syntax for viewing messages.

## Facts
- Command executed: himalaya message show --account default id 112047
- The 'show' subcommand is unrecognized by the himalaya CLI
- The exit code was 0 despite the error message being printed to stdout/stderr

## Concepts
- CLI subcommand error
- himalaya CLI

_Importance: 2 · Confidence: 1_
