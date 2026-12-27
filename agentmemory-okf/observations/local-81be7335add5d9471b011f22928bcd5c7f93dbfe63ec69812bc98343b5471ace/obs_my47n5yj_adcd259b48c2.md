---
type: CommandRun
title: Nightly OKF index script wait timed out
description: process_manage wait on nightly_okf_index.sh exceeded 180s clamped limit
resource: agentmemory://observation/obs_my47n5yj_adcd259b48c2
tags: ["process management", "SSH tunnel", "timeout handling", "nightly index script", "commandrun"]
timestamp: 2026-12-26T09:21:52.363440+00:00
source: agentmemory
session_id: local-81be7335add5d9471b011f22928bcd5c7f93dbfe63ec69812bc98343b5471ace
importance: 4
confidence: 1
---
# Summary

The process_manage tool waited up to 180 seconds (clamped from the requested 300) for the nightly_okf_index.sh script to complete, but the process was still running when the window elapsed. The script established an SSH tunnel (PID 14220) on macOS 27.0 and reported "Tunnel is already running." This is not an error; the process remains active and should be polled again later.

## Facts
- Tool: process_manage, action: wait, session_id: proc_10bd4ede0d1e
- Command: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh
- Requested timeout 300s, clamped to configured limit of 180s; duration 180133ms
- Result status: timeout, is_error: false; process still running after 198s uptime
- SSH tunnel running (PID 14220), warning: Tunnel is already running
- Output includes macOS 27.0 BuildVersion 26A428 and network interface config

## Concepts
- process management
- SSH tunnel
- timeout handling
- nightly index script

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 4 · Confidence: 1_
