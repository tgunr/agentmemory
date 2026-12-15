---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempted to list envelopes for a specific date
resource: agentmemory://observation/obs_mumoqljy_ca983c2483df
tags: ["CLI syntax error", "backend configuration", "himalaya CLI", "commandrun"]
timestamp: 2026-09-29T13:01:27.834766+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20260929_080050
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes using the himalaya CLI failed twice: first due to incorrect syntax regarding the 'date' argument, and second because the 'default' account lacks an 'auto' backend configuration. This prevents visibility into current envelope states.

## Facts
- Command failed due to unexpected argument 'date'
- Secondary error: No backend matching 'auto' is configured for the 'default' account
- Exit code was 0 despite error messages in stdout

## Concepts
- CLI syntax error
- backend configuration
- himalaya CLI

_Importance: 3 · Confidence: 1_
