---
type: CommandRun
title: Failed execution of hermes model
description: Attempted to run hermes model via terminal command
resource: agentmemory://observation/obs_mufofd16_a92eabf53863
tags: ["interactive terminal", "non-interactive subprocess", "process restart", "hermes", "commandrun"]
timestamp: 2026-09-24T15:18:20.341357+00:00
source: agentmemory
session_id: 20260924_101301_9370e6
importance: 3
confidence: 1
---
# Summary

An attempt was made to run the 'hermes model' command, but it failed because the tool requires an interactive TTY session. Additionally, a warning indicates that the existing service process (pid 4955) may be serving outdated code and requires a manual restart.

## Facts
- Command 'hermes model' failed because it requires an interactive terminal.
- Process [default] pid 4955 is in a pending restart state.
- The command cannot be executed through a non-interactive subprocess or pipe.

## Concepts
- interactive terminal
- non-interactive subprocess
- process restart
- hermes

_Importance: 3 · Confidence: 1_
