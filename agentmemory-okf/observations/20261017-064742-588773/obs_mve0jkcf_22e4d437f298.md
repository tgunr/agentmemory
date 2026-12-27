---
type: CommandRun
title: Checked systemd for syncoid timer units
description: No syncoid-related .wants entries found
resource: agentmemory://observation/obs_mve0jkcf_22e4d437f298
tags: ["systemd", "syncoid", "timer units", "commandrun"]
timestamp: 2026-10-18T16:01:41.820102+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 2
confidence: 1
---
# Summary

The check found no syncoid-related systemd timer or service unit entries in the inspected .wants directories. This indicates syncoid is not currently enabled through those systemd wants paths on the system.

## Facts
- Command listed /etc/systemd/system/timers.target.wants/ and piped matching /etc/systemd/system/*.wants/ entries through grep -i syncoid
- No syncoid-related systemd unit links were returned
- Exit code 1 indicates grep found no matching lines

## Concepts
- systemd
- syncoid
- timer units

## Files
- `/etc/systemd/system/timers.target.wants/`
- `/etc/systemd/system/*.wants/`

_Importance: 2 · Confidence: 1_
