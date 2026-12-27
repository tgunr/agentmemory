---
type: CommandRun
title: Nightly OKF index script still running after wait
description: process_manage wait timed out at 180s for proc_f7ca239206f6
resource: agentmemory://observation/obs_my1dtwoi_c83fb5e20355
tags: ["cron job", "nightly index", "process polling", "SSH tunnel", "commandrun"]
timestamp: 2026-12-24T09:51:46.098351+00:00
source: agentmemory
session_id: local-a83385db4c0b240be9bf7038e88955c348bb8e294d96632f29ccfa7477665f5b
importance: 4
confidence: 1
---
# Summary

The nightly OKF index process remained active after a 180-second wait and did not finish within the polling window. It has been running for 650 seconds; the observed output includes system/network details and an already-running SSH tunnel. The process should be polled again later for completion.

## Facts
- Command: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh
- Wait window: 180 seconds elapsed
- Process status: still running
- Process uptime: 650s
- Output included macOS 27.0 build 26A428, XQuartz display, and network interface details
- SSH tunnel already running on PID 14220

## Concepts
- cron job
- nightly index
- process polling
- SSH tunnel

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 4 · Confidence: 1_
