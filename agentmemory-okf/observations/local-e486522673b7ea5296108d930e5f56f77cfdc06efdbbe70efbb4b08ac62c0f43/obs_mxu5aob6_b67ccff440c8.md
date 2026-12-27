---
type: CommandRun
title: List hermes cron jobs on davec's machine
description: Ran hermes cron list filtered and formatted via grep/paste/sed
resource: agentmemory://observation/obs_mxu5aob6_b67ccff440c8
tags: ["hermes cron job management", "shell text processing with grep paste sed", "commandrun"]
timestamp: 2026-12-19T08:18:28.626190+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 4
confidence: 1
---
# Summary

A terminal command successfully listed 10 hermes cron jobs from /home/davec, filtering and joining ID/status lines with Name lines using grep, paste, and sed. Eight jobs are active and two are paused, covering audits, mirrors, briefings, mail monitoring, reminders, sync, and cleanup tasks.

## Facts
- Command: cd /home/davec && hermes cron list 2>&1 | grep -E '^\s{2}[0-9a-f]{12} \[|Name:' | paste - - | sed 's/\s\+/ /g'
- Duration: 5647 ms, exit code: 0, status: ok, error_message: null
- 10 cron jobs returned: 8 active, 2 paused
- Active jobs: Daily Unfinished-Session Audit (6be6f050b670), agentmemory-okf-mirror (9dfd463ca7d0), Morning briefing (a9b330e497a5), Important-mail monitor (4146a8cc1cca), Evening wind-down (579965e2d62f), Workday start reminder (d83aeb5238b5), shared-skills-sync (416d80c0427d), prune-request-dumps (a698dc8ffaab)
- Paused jobs: hermes-conversations-okf-mirror (4b310d35c4fd), nightly-okf-index (df2ba22a5941)
- Task ID: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43

## Concepts
- hermes cron job management
- shell text processing with grep paste sed

_Importance: 4 · Confidence: 1_
