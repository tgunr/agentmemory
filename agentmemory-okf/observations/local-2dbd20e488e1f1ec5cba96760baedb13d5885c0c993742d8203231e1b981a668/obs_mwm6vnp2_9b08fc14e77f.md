---
type: CommandRun
title: Himalaya CLI error
description: Attempting to list envelopes via himalaya CLI
resource: agentmemory://observation/obs_mwm6vnp2_9b08fc14e77f
tags: ["CLI configuration", "backend configuration", "himalaya", "commandrun"]
timestamp: 2026-11-18T14:00:55.476596+00:00
source: agentmemory
session_id: local-2dbd20e488e1f1ec5cba96760baedb13d5885c0c993742d8203231e1b981a668
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes using the Himalaya CLI failed because no backend is configured for the 'auto' setting. This prevents access to the requested envelope data.

## Facts
- Command executed: himalaya --json envelope list --page-size 30
- Exit code: 1
- Error message: No backend matching `auto` is configured for this account

## Concepts
- CLI configuration
- backend configuration
- himalaya

_Importance: 3 · Confidence: 1_
