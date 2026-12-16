---
type: CommandRun
title: Failed Himalaya command execution
description: Attempted to list envelopes using himalaya CLI
resource: agentmemory://observation/obs_mtr4rhfh_531d4c3df93c
tags: ["CLI argument parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T11:01:25.365974+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_060022
importance: 2
confidence: 1
---
# Summary

The attempt to list envelopes via the Himalaya CLI failed because the --account flag was provided in an invalid position or is not a recognized option for the base command. This prevents the retrieval of envelope data for the specified date.

## Facts
- Command used: himalaya --account default envelope list date 2026-09-07 -o json
- Error received: unexpected argument '--account' found
- The CLI expects arguments in a different order or does not support --account as a global flag

## Concepts
- CLI argument parsing
- himalaya CLI

_Importance: 2 · Confidence: 1_
