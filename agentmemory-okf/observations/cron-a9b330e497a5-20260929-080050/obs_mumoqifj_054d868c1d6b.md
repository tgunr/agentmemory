---
type: CommandRun
title: Verify himalaya installation and check envelope list
description: Attempting to list envelopes for a specific date
resource: agentmemory://observation/obs_mumoqifj_054d868c1d6b
tags: ["CLI argument error", "himalaya CLI", "commandrun"]
timestamp: 2026-09-29T13:01:23.787252+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20260929_080050
importance: 2
confidence: 1
---
# Summary

The user attempted to list envelopes using a 'date' argument, which resulted in a CLI usage error. This indicates that the 'himalaya' tool does not support a 'date' flag in the 'envelope list' command context.

## Facts
- himalaya is installed at /opt/homebrew/bin/himalaya
- The command 'himalaya envelope list --account default date 2026-09-29' failed
- The 'date' argument is invalid for the 'envelope list' command

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 2 · Confidence: 1_
