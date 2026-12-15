---
type: CommandRun
title: Execute nightly OKF index script
description: Running background maintenance script via bash
resource: agentmemory://observation/obs_mx4hh8yo_4882bdc26c0f
tags: ["background process", "nightly indexing", "process polling", "commandrun"]
timestamp: 2026-12-01T09:17:30.144202+00:00
source: agentmemory
session_id: local-4866c6621b3bd0a92f33ea1897c1174b3e7f7a49728b1099001dba08b5dfa6dd
importance: 4
confidence: 1
---
# Summary

The nightly OKF indexing script was initiated. Due to timeout constraints, it is running as a tracked background process and must be monitored using process_manage(action='poll') or process_manage(action='wait') because async completion notifications are unavailable in this session.

## Facts
- Command executed: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh
- The process was automatically promoted to a background process because the requested timeout (900s) exceeded the 600s cap
- Session ID for tracking: proc_b12ec2ed023d
- PID: 26646

## Concepts
- background process
- nightly indexing
- process polling

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 4 · Confidence: 1_
