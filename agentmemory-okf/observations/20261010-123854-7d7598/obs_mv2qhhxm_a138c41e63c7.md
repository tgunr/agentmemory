---
type: CommandRun
title: Checked Cua daemon and Hermes gateway processes
description: Diagnostic command to inspect running daemons on macOS
resource: agentmemory://observation/obs_mv2qhhxm_a138c41e63c7
tags: ["daemon process monitoring", "Cua driver daemon", "Hermes gateway", "browser harness", "commandrun"]
timestamp: 2026-10-10T18:34:41.287601+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 4
confidence: 1
---
# Summary

Ran ps and cua-driver status commands to verify the Cua driver daemon and Hermes gateway processes are running. The Cua driver daemon (PID 17173) is active with a socket at the user cache path, though no policies are configured. Two Hermes gateway daemon processes are running under python3 -m browser_harness.daemon, plus a bash snapshot script for hermes-agent baseline verification.

## Facts
- Cua driver daemon is running with PID 17173 at /Applications/CuaDriver.app/Contents/MacOS/cua-driver serve
- Cua driver socket: /Users/davec/Library/Caches/cua-driver/cua-driver.sock; permission mode: standard; all policies configured=false
- Hermes gateway daemon processes running: PID 12319 and 19039 (python3 -m browser_harness.daemon)
- Hermes agent baseline build snapshot exists at /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-snap-3ff3b1730f0d.sh
- Command completed successfully with exit code 0

## Concepts
- daemon process monitoring
- Cua driver daemon
- Hermes gateway
- browser harness

## Files
- `/Applications/CuaDriver.app/Contents/MacOS/cua-driver`
- `/Users/davec/Library/Caches/cua-driver/cua-driver.sock`
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-snap-3ff3b1730f0d.sh`

_Importance: 4 · Confidence: 1_
