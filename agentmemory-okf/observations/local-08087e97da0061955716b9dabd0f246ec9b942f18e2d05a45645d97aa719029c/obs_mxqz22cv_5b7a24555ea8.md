---
type: CommandRun
title: List Himalaya email envelopes
description: Executing terminal command to view email inbox
resource: agentmemory://observation/obs_mxqz22cv_5b7a24555ea8
tags: ["CLI email client", "himalaya", "ZFS dataset maintenance", "syncoid-runner", "cron jobs", "commandrun"]
timestamp: 2026-12-17T03:00:30.703951+00:00
source: agentmemory
session_id: local-08087e97da0061955716b9dabd0f246ec9b942f18e2d05a45645d97aa719029c
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list the contents of their Himalaya email account. The output reveals a mix of personal emails and automated system notifications regarding ZFS dataset maintenance via syncoid-runner.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25
- Output contains a list of recent emails including system cron notifications from root@pve
- Cron notifications relate to syncoid-runner cleanup tasks for various ZFS datasets (dpool, rpool/ROOT/pve-1, beta/zips, alpha/documentation, etc.)

## Concepts
- CLI email client
- himalaya
- ZFS dataset maintenance
- syncoid-runner
- cron jobs

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
