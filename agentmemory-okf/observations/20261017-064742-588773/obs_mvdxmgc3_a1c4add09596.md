---
type: CommandRun
title: Check for syncoid systemd timer symlink
description: Verified whether syncoid is enabled in timers.target.wants
resource: agentmemory://observation/obs_mvdxmgc3_a1c4add09596
tags: ["systemd timers", "syncoid backup scheduling", "systemd unit enablement", "commandrun"]
timestamp: 2026-10-18T14:39:57.743321+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

Ran a command to check whether a syncoid systemd timer is enabled by listing timers.target.wants and grepping for syncoid. Grep returned exit code 1 with empty output, meaning no syncoid timer symlink is present, so syncoid is not currently scheduled via systemd timers on this system.

## Facts
- Command: ls -la /etc/systemd/system/timers.target.wants/ 2>&1 | grep -i syncoid
- Exit code: 1 (grep found no matches)
- Workdir: /Users/davec/.hermes/profiles/systems/workspace/pveroot
- No syncoid timer symlink exists in /etc/systemd/system/timers.target.wants/

## Concepts
- systemd timers
- syncoid backup scheduling
- systemd unit enablement

## Files
- `/etc/systemd/system/timers.target.wants/`

_Importance: 4 · Confidence: 1_
