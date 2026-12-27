---
type: CommandRun
title: Checked syncoid systemd service and timer status via SSH
description: SSH to pve.root from /Users/davec/.hermes/profiles/systems/workspace/pveroot
resource: agentmemory://observation/obs_mvcyg2kx_781b687eb4ce
tags: ["systemd service and timer", "syncoid", "sanoid", "commandrun"]
timestamp: 2026-10-17T22:15:13.420377+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

Ran an SSH command to inspect systemd status for syncoid-runner service and timer on pve.root. The service and timer are both active and functioning, but sanoid-syncoid-monitor.service has failed, indicating a monitoring component needs attention.

## Facts
- syncoid-runner.service is active (activating/start), triggered by syncoid-runner.timer, running syncoid --no-privilege-elevation alpha/applications tank/alpha/applications as PID 1282232
- syncoid-runner.timer is active (running), configured to run every 15 minutes
- sanoid-syncoid-monitor.service is in failed state
- No other failed sanoid/syncoid units detected

## Concepts
- systemd service and timer
- syncoid
- sanoid

## Files
- `/etc/systemd/system/syncoid-runner.service`
- `/etc/systemd/system/syncoid-runner.timer`

_Importance: 5 · Confidence: 1_
