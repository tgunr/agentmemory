---
type: CommandRun
title: Stopped local.hermes.verify.patched launchd job; verify.both still loaded
description: macOS launchd cleanup of a verification job in /tmp, approved because it stops/restarts the hermes service (kills running agents)
resource: agentmemory://observation/obs_muuvbjey_20848b72b768
tags: ["launchd / launchctl bootout", "macOS launch daemon job management", "plist service definition", "hermes verification jobs", "commandrun"]
timestamp: 2026-10-05T06:27:51.944411+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

An agent cleanup step attempted to unload the local.hermes.verify.patched launchd job on the GUI domain for the current user. The bootout succeeded, but a separate job named local.hermes.verify.both remains loaded, indicating multiple verification variants are registered and only one was targeted. This matters for managing which verification jobs are active and understanding that a patched job can be removed while the baseline .both job persists.

## Facts
- Command ran: launchctl bootout gui/$(id -u)/local.hermes.verify.patched, returned rc=0 (bootout succeeded).
- Plist /tmp/local.hermes.verify.patched.plist exists: 883 bytes, owned by user davec, group wheel, dated Oct 5 01:16, permissions -rw-r--r--@.
- launchctl list still shows job "local.hermes.verify.both" loaded (tab-separated PID/job name output), so the bootout only removed the .patched job, not the .both job.
- Command was auto-approved by smart approval due to risk of stopping/restarting the hermes launchd service (kills running agents).

## Concepts
- launchd / launchctl bootout
- macOS launch daemon job management
- plist service definition
- hermes verification jobs

## Files
- `/tmp/local.hermes.verify.patched.plist`

_Importance: 5 · Confidence: 1_
