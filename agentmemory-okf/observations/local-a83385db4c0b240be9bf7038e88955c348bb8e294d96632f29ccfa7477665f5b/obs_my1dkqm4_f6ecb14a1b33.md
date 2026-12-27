---
type: CommandRun
title: Nightly OKF index script still running after wait timeout
description: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh — process running, wait clamped to 180s
resource: agentmemory://observation/obs_my1dkqm4_f6ecb14a1b33
tags: ["cron job", "SSH tunnel", "process polling", "nightly index", "commandrun"]
timestamp: 2026-12-24T09:44:38.332980+00:00
source: agentmemory
session_id: local-a83385db4c0b240be9bf7038e88955c348bb8e294d96632f29ccfa7477665f5b
importance: 3
confidence: 1
---
# Summary

A nightly OKF index cron job was polled via process_manage wait. The wait was clamped to 180s and the underlying bash script is still running (uptime 222s). The script brought up/verified an SSH tunnel (PID 14220) which was already running, producing a duplicate-tunnel warning. No failure; poll again later.

## Facts
- Process session proc_f7ca239206f6 running "bash /Users/davec/.hermes/scripts/nightly_okf_index.sh"
- Requested wait of 590s was clamped to configured limit of 180s; process still running after 222s uptime
- Output shows network interfaces (127.51.68.120, 10.1.2.7, 192.168.88.7) and macOS ProductVersion 27.0 (Build 26A428)
- SSH tunnel (PID 14220) already running; warning "Tunnel is already running" emitted twice
- No error; status ok, process_running true

## Concepts
- cron job
- SSH tunnel
- process polling
- nightly index

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 3 · Confidence: 1_
