---
type: CommandRun
title: Parse Frequency and Retention Policies
description: Script to parse frequency and retention policies for syncoid-runner
resource: agentmemory://observation/obs_msvpmkx1_0654f56559c8
tags: ["Frequency parsing", "Retention policies", "commandrun"]
timestamp: 2026-08-16T11:16:50.906463+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260816_061358
importance: 8
confidence: 0.9
---
# Summary

The agent executed a command to parse frequency and retention policies from the syncoid-runner script. This is critical for managing file retention and cleanup workflows.

## Facts
- Executed command: ssh pve.root "sed -n '80,400p' /usr/local/bin/syncoid-runner"
- Script parses frequency and retention policies

## Concepts
- Frequency parsing
- Retention policies

## Files
- `/usr/local/bin/syncoid-runner`

_Importance: 8 · Confidence: 0.9_
