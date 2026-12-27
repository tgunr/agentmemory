---
type: CommandRun
title: Remote macOS log search for permission/download errors via SSH
description: Searched mini.local unified logs over the last 3 hours for permErr, -54, and downloadFileSpec
resource: agentmemory://observation/obs_my1i4mgp_3c73de03488a
tags: ["macOS unified logging", "log show predicate", "SSH remote execution", "Bluetooth RSSI telemetry", "FileProvider / CFNetwork task resume", "commandrun"]
timestamp: 2026-12-24T11:52:04.537902+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 2
confidence: 1
---
# Summary

A remote diagnostic query was run against mini.local's macOS unified logs to locate permission or file-download errors. The results were dominated by benign Bluetooth RSSI -54 telemetry and a single FileProvider task resume, suggesting the targeted failures did not clearly appear in the sampled log window.

## Facts
- Executed via ssh to mini.local: /usr/bin/log show --last 3h --style compact --info with a predicate matching eventMessage containing "permErr", "-54", or "downloadFileSpec"
- Output filtered through grep -v -i "SiriRepresentation" and limited to the first 40 lines with head -40
- Results included repeated bluetoothd Core Bluetooth packets reporting rssi -54 at 2026-12-24 02:52 UTC, plus one FileProviderExt/CFNetwork task resume entry (task E578F736-33CD-42BD-B9C3-54CB1A02B030)
- Command completed successfully in about 4 seconds with no error; matched output was mostly noise rather than clear permission or download failures

## Concepts
- macOS unified logging
- log show predicate
- SSH remote execution
- Bluetooth RSSI telemetry
- FileProvider / CFNetwork task resume

_Importance: 2 · Confidence: 1_
