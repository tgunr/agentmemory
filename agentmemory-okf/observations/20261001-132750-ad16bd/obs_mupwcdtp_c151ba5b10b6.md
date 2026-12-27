---
type: CommandRun
title: Hermes kanban task t_5054147f confirmed running; no profile-hiding mechanism found
description: Post-tool observation of kanban roster, worker process, and profile config grep
resource: agentmemory://observation/obs_mupwcdtp_c151ba5b10b6
tags: ["Hermes kanban task tracking", "worker process lifecycle", "profile configuration", "kanban roster visibility", "commandrun"]
timestamp: 2026-10-01T18:57:40.089552+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

Checked the Hermes kanban board and confirmed task t_5054147f (image classification support) is actively running via a long-lived python worker. Also investigated whether a profile can be hidden or excluded from the kanban roster by searching the profile and kanban source/docs; no such mechanism exists in the checked files.

## Facts
- Kanban task t_5054147f is "running" in the default lane: "Implement PNG, SVG, and DXF classification support"
- Worker process PID 69308 is alive, elapsed 01:14:08, running python3 hermes_cli.main chat for task t_5054147f with toolsets including kanban
- Grep for hide_from/excluded/suppress/kanban_enabled/worker_lane/no_kanban in profiles.py, kanban_decompose.py, and kanban.md found no profile-exclusion-from-kanban mechanism
- Only unrelated matches: contextlib.suppress usages and --clone-all exclusion comments in profiles.py

## Concepts
- Hermes kanban task tracking
- worker process lifecycle
- profile configuration
- kanban roster visibility

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/profiles.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_decompose.py`
- `/Users/davec/.hermes/hermes-agent/website/docs/user-guide/features/kanban.md`

_Importance: 5 · Confidence: 1_
