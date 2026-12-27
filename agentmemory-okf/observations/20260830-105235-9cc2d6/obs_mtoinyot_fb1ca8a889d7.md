---
type: CommandRun
title: hermes cron show is not a valid subcommand
description: Attempted to query cron status for six gateway IDs
resource: agentmemory://observation/obs_mtoinyot_fb1ca8a889d7
tags: ["hermes CLI cron subcommands", "gateway restart after code update", "mixed sys.modules", "commandrun"]
timestamp: 2026-09-05T15:07:17.207613+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

A shell loop attempted to run `hermes cron show` for six gateway IDs, but `show` is not a valid subcommand of the hermes CLI's cron module. The command failed identically for each ID while also warning that running gateways may be serving stale modules after a prior `hermes update`.

## Facts
- Command looped over six IDs: 4146a8cc1cca, d83aeb5238b5, 9dfd463ca7d0, 4b310d35c4fd, 579965e2d62f, df2ba22a5941
- hermes cron does not support 'show'; valid choices are list, create, add, edit, pause, resume, run, remove, rm, delete, status, runs, history, incidents, notepad, doctor, tick
- Each invocation displayed a warning that a previous hermes update pulled new code but did not restart running gateways, risking mixed sys.modules
- Overall shell loop exit code was 0 despite per-command hermes errors

## Concepts
- hermes CLI cron subcommands
- gateway restart after code update
- mixed sys.modules

_Importance: 3 · Confidence: 1_
