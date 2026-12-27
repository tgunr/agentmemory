---
type: CommandRun
title: Nightly OKF index script still running after wait
description: process_manage wait on cron task nightly_okf_index.sh
resource: agentmemory://observation/obs_my1dpcfp_5513d4e9e465
tags: ["nightly batch indexing", "cron job", "SSH tunnel", "commandrun"]
timestamp: 2026-12-24T09:48:13.237301+00:00
source: agentmemory
session_id: local-a83385db4c0b240be9bf7038e88955c348bb8e294d96632f29ccfa7477665f5b
importance: 3
confidence: 1
---
# Summary

The nightly OKF indexing script triggered by cron is still executing after ~7 minutes. The process is healthy; an SSH tunnel was already running (PID 14220) and the script continued. No error occurred; further polling is needed for completion.

## Facts
- Command: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh
- Process status: still running, uptime 437s
- Wait window of 180s elapsed; timeout is not an error
- SSH tunnel already running (PID 14220); warning emitted but non-fatal
- Environment: macOS 27.0 (Build 26A428), XQuartz display active
- Network interfaces include 127.51.68.120, 10.1.2.7, 192.168.88.7

## Concepts
- nightly batch indexing
- cron job
- SSH tunnel

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 3 · Confidence: 1_
