---
type: CommandRun
title: Himalaya envelope list command failure
description: Attempting to list envelopes for 2026-09-09
resource: agentmemory://observation/obs_mttt7ntw_62f6ede915e2
tags: ["CLI argument parsing", "himalaya CLI", "envelope management", "commandrun"]
timestamp: 2026-09-09T08:01:23.278868+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_030058
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes via the Himalaya CLI failed because the CLI incorrectly parsed the 'date' argument as the '--page-size' value. This indicates a syntax error in the command construction or a change in the CLI's argument parsing logic.

## Facts
- Command used: himalaya envelope list --account default -s date -o json date 2026-09-09
- Error: invalid value 'date' for '--page-size <NUMBER>': invalid digit found in string
- Exit code was 0 despite the error message being returned in stdout/stderr

## Concepts
- CLI argument parsing
- himalaya CLI
- envelope management

_Importance: 3 · Confidence: 1_
