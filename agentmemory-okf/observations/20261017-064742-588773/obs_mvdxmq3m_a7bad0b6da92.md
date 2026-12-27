---
type: CommandRun
title: Check syncoid systemd integration found nothing
description: Ran terminal command to list systemd wants directories for syncoid entries
resource: agentmemory://observation/obs_mvdxmq3m_a7bad0b6da92
tags: ["systemd", "syncoid", "systemd service", "systemd timer", "systemd wants directory", "commandrun"]
timestamp: 2026-10-18T14:40:10.397427+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 3
confidence: 1
---
# Summary

A terminal command was run to determine whether syncoid is configured as a systemd service or timer by inspecting the timers.target.wants and multi-user.target.wants directories. No syncoid entries were found in either location, indicating syncoid is not set up to run under systemd on this system.

## Facts
- Command checked /etc/systemd/system/timers.target.wants/ and /etc/systemd/system/multi-user.target.wants/ for syncoid
- Output contained only "---" separator, meaning both ls commands returned nothing
- grep -i syncoid exited with code 1 (no matches found)
- No syncoid systemd service or timer is installed in either wants directory

## Concepts
- systemd
- syncoid
- systemd service
- systemd timer
- systemd wants directory

## Files
- `/etc/systemd/system/timers.target.wants/`
- `/etc/systemd/system/multi-user.target.wants/`

_Importance: 3 · Confidence: 1_
