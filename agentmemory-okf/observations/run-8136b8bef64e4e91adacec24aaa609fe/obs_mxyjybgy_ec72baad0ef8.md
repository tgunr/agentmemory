---
type: CommandRun
title: Inspect Hermes profiles and kanban workspace sizes
description: Terminal command via execute_code listing profiles, kanban logs, workspace disk usage, and attachments directory
resource: agentmemory://observation/obs_mxyjybgy_ec72baad0ef8
tags: ["Hermes profiles", "kanban workspace disk usage", "terminal execution via execute_code", "commandrun"]
timestamp: 2026-12-22T10:19:51.058726+00:00
source: agentmemory
session_id: run_8136b8bef64e4e91adacec24aaa609fe
importance: 2
confidence: 1
---
# Summary

The agent inspected the local Hermes installation to understand its profile and kanban layout before further work. The command confirmed four profiles, recent kanban logs, and disk usage across workspace directories, including one 1.4M workspace.

## Facts
- Command executed: ls /home/davec/.hermes/profiles, ls /home/davec/.hermes/kanban/logs | tail -5, du -sh /home/davec/.hermes/kanban/workspaces/*, and ls -la /home/davec/.hermes/kanban/attachments | head, using a 90s timeout.
- Profiles directory contains ctc, default, free, and systems.
- Kanban logs tail shows t_f7cbf429.log, t_f8d7ce26.log, t_fc8bd9e6.log, t_fedb3653.log, t_ffa2872e.log.
- Workspace sizes: t_095f8e94 5.0K, t_144508f3 63K, t_3acafcc6 1.4M, t_7af13b2d 9.5K, t_9055f7da 512, t_912d0aa4 9.5K, t_dd4ebcfb 26K.
- Attachments directory contains 65 entries with ownership davec:davec; listing truncated by head.
- Command succeeded with exit_code 0; output was 957 bytes, not truncated; duration 0.13 seconds.

## Concepts
- Hermes profiles
- kanban workspace disk usage
- terminal execution via execute_code

## Files
- `/home/davec/.hermes/profiles`
- `/home/davec/.hermes/kanban/logs`
- `/home/davec/.hermes/kanban/workspaces`
- `/home/davec/.hermes/kanban/attachments`

_Importance: 2 · Confidence: 1_
