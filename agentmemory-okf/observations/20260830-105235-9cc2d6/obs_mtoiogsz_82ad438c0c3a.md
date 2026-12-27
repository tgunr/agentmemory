---
type: CommandRun
title: hermes cron --help output captured
description: Ran hermes cron --help to discover CLI subcommands
resource: agentmemory://observation/obs_mtoiogsz_82ad438c0c3a
tags: ["CLI help discovery", "hermes cron", "durable scheduler", "shell hooks", "commandrun"]
timestamp: 2026-09-05T15:07:40.687541+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

Executed hermes cron --help to inspect the available cron scheduler subcommands and options. The output reveals a durable job scheduler with lifecycle commands (create/edit/pause/resume/remove), execution controls (run/tick), diagnostics (status/doctor/incidents), and a persistent KV notepad feature. The --accept-hooks option relates to shell hook auto-approval behavior.

## Facts
- hermes cron subcommands: list, create (add), edit, pause, resume, run, remove (rm, delete), status, runs (history), incidents, notepad, doctor, tick
- --accept-hooks flag auto-approves unseen shell hooks without TTY prompt, equivalent to HERMES_ACCEPT_HOOKS=1 or hooks_auto_accept: true
- Command exit code was 0 with no error

## Concepts
- CLI help discovery
- hermes cron
- durable scheduler
- shell hooks

## Files
- `hermes`

_Importance: 3 · Confidence: 1_
