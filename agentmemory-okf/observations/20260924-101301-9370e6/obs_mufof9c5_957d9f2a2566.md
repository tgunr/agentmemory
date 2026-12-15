---
type: CommandRun
title: Failed hermes model current command
description: Attempted to check the current hermes model via CLI
resource: agentmemory://observation/obs_mufof9c5_957d9f2a2566
tags: ["CLI arguments", "process management", "hermes cli", "commandrun"]
timestamp: 2026-09-24T15:18:15.552238+00:00
source: agentmemory
session_id: 20260924_101301_9370e6
importance: 3
confidence: 1
---
# Summary

The user attempted to query the current model using a non-existent subcommand. The output indicates that the hermes server is running an older version and requires a manual restart to apply updates.

## Facts
- Command `hermes model current` resulted in an "unrecognized arguments" error
- A background process `serve [default]` with PID 4955 is pending a manual restart
- The running process may be serving outdated pre-update code
- Hermes CLI supports various flags including --model, --provider, and --reasoning

## Concepts
- CLI arguments
- process management
- hermes cli

_Importance: 3 · Confidence: 1_
